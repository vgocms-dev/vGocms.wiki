# Hướng dẫn Cloudflare cho Site Public API

## 1. Phạm vi

**API public multi-site** (chỉ GET trên nhóm này):

| Đường dẫn | Mô tả ngắn |
|-----------|------------|
| `/api/sites/:slug/settings` | Cấu hình public (logo, SEO, v.v.) |
| `/api/sites/:slug/videos` | Danh sách video, filter, phân trang |
| `/api/sites/:slug/videos/top-views` | Top theo ngày/tuần/tháng |
| `/api/sites/:slug/videos/:vslug/related` | Video liên quan |
| `/api/sites/:slug/videos/:vslug` | Chi tiết video |
| `/api/sites/:slug/taxonomies` | Taxonomy |
| `/api/sites/:slug/tags` | Tags (count, phân trang, flat sitemap) |
| `/api/sites/:slug/home-taxonomy-rows` | Hàng taxonomy trang chủ |
| `/api/sites/:slug/ads` | Quảng cáo theo site |
| `/api/sites/:slug/menus/:mslug` | Menu |
| `/api/sites/:slug/persons/:pslug` | Chi tiết người (diễn viên/đạo diễn) |
| `/api/sites/:slug/actors` | Danh sách diễn viên |
| `/api/sites/:slug/directors` | Danh sách đạo diễn |
| `/api/sites/:slug/stars` | Danh sách “sao” |

**Rate limit phía ứng dụng:** nhóm `router.Group("/api/sites")` gắn `IPRateLimiter(120, time.Minute)` — tối đa **120 request/phút/IP** (Redis). Nếu Redis lỗi hoặc không có Redis, middleware **fail-open** (không chặn). Vì vậy không nên chỉ dựa vào giới hạn này khi traffic lớn hoặc khi Redis gặp sự cố; nên bổ sung **WAF / Rate Limiting trên Cloudflare** và giám sát Redis.

## 2. DNS và SSL/TLS

- Bật proxy (đám mây cam) cho bản ghi trỏ tới origin API / site.
- **SSL/TLS** — chế độ **Full (strict)** nếu origin có chứng chỉ hợp lệ; tránh Full đơn thuần nếu origin là HTTP không an toàn lâu dài.
- **Minimum TLS** — nên từ 1.2 trở lên (1.3 nếu stack origin hỗ trợ).
- **HSTS** — có thể bật ở Cloudflare; lưu ý ứng dụng cũng set header bảo mật (ví dụ CSP) trong `middlewares/security.go`, không trùng cấu hình gây khó debug.

## 3. WAF (Web Application Firewall)

- Bật **Managed Rules** (và gói OWASP nếu dùng gói Pro/Business phù hợp) để chặn payload / signature phổ biến.
- **Custom rule gợi ý** cho API site:
  - URI Path chứa `/api/sites/` **và** phương thức **không phải** `GET` hoặc `OPTIONS` → chặn hoặc challenge (public API hiện chỉ đăng ký GET; `OPTIONS` dùng cho CORS preflight).
  - Tùy chọn: giới hạn độ dài query string hoặc số tham số nếu thấy abuse (một số endpoint có nhiều filter: `category`, `country`, `q`, v.v.).

Lưu ý: CORS preflight `OPTIONS` phải **được phép** tới đúng origin đã cấu hình; rule WAF không được cắt nhầm preflight hợp lệ.

## 4. Rate limiting trên Cloudflare

- **Origin:** 120 req/phút/IP (Redis), có fail-open.
- **Cloudflare Rate Limiting (hoặc Advanced Rate Limiting):** nên đặt rule bổ sung, ví dụ:
  - Theo **IP nguồn** + path bắt đầu bằng `/api/sites/`.
  - Ngưỡng có thể cao hơn hoặc thấp hơn 120/phút tùy hành vi người dùng thật; mục tiêu là giảm burst và scrape trước khi tới origin.

**Quan trọng — IP client và origin:**

- Rate limit trong Go dùng `c.ClientIP()`. Nếu **chưa** cấu hình tin cậy reverse proxy (ví dụ `SetTrustedProxies` với dải IP Cloudflare) hoặc đọc header client thực (`CF-Connecting-IP` sau khi tin cậy Cloudflare), mọi request qua CDN có thể bị tính **cùng một IP** (IP edge), khiến giới hạn Redis **không còn “mỗi người dùng một bucket”**.

Khuyến nghị vận hành:

1. Trên Cloudflare: rate limit theo visitor/IP thật (Cloudflare đã thấy client).
2. Trên origin: cấu hình tin cậy proxy Cloudflare và/hoặc dùng header hợp lệ để log và rate limit Redis phản ánh đúng client (xem mục 7).

## 5. Bot Fight Mode / Super Bot Fight

- API danh sách (`/videos`, `/tags`, v.v.) dễ bị scrape. Bật **Bot Fight** hoặc **Super Bot Fight** (theo gói) để giảm traffic bot tự động.
- Cân bằng: một số client hợp lệ (SEO, monitoring) có thể cần allowlist hoặc rule ngoại lệ theo User-Agent / ASN nếu cần.

## 6. Cache Rules (CDN)

Nhiều handler set `Cache-Control` và/hoặc `X-Cache` (HIT/MISS). Chiến lược gợi ý:

- Ưu tiên **tôn trọng header từ origin** (`Respect Strong/Standard` tùy sản phẩm Cloudflare), tránh cache sai TTL.
- **Cache key** phải gồm **toàn bộ query string** vì:
  - `lang` (và với license extended, `Accept-Language`) ảnh hưởng nội dung.
  - `page`, `limit`, filter (`sort`, `category`, `q`, …) thay đổi payload.

**Giới hạn query phía app (để tránh response quá lớn và hiểu cache):**

| Endpoint / khu vực | Tham số | Ghi chú |
|--------------------|---------|---------|
| `.../videos` | `page`, `limit` | Mặc định `limit=24`, tối đa **60** |
| `.../videos/top-views` | `limit` | Mặc định 10, tối đa **50** |
| `.../videos/.../related` | `limit` | Mặc định 12, trong khoảng **1–24** |
| `.../persons/...` | `page`, `limit` | `limit` tối đa **60** |
| `.../tags` | `limit`, `page`; `flat_offset`, `flat_limit`, `langs` | Phân trang tối đa **5000**/trang; `flat_limit` tối đa **50000** |

Tránh rule “cache mọi thứ `/api/sites/*` một TTL cố định” mà bỏ qua query — dễ trả nhầm ngôn ngữ hoặc trang.

## 7. Firewall origin (chỉ Cloudflare → server)

- **Origin chỉ nhận traffic từ Cloudflare:** giới hạn firewall ở máy chủ/VPC chỉ cho phép [dải IP Cloudflare](https://www.cloudflare.com/ips/) (IPv4/IPv6 theo tài liệu chính thức), tránh bypass CDN.
- **Đường admin** (`/:adminPrefix/...`) nếu public: cân nhắc IP allowlist, VPN, hoặc tách hostname; không thuộc Site Public API nhưng cùng binary thường cần bảo vệ riêng.

**Client IP thật sau CDN:** sau khi chỉ cho Cloudflare kết nối tới origin, cấu hình ứng dụng tin cậy proxy và lấy IP visitor đúng (ví dụ qua `CF-Connecting-IP` khi đã xác thực request đến từ Cloudflare), để rate limit Redis và log có ý nghĩa.

## 8. DDoS

- **Network-layer DDoS** — bảo vệ mặc định khi domain dùng Cloudflare proxy.
- **HTTP DDoS Managed Rules** — bật và điều chỉnh sensitivity nếu thấy tấn công lớp ứng dụng.

## 9. Observability

- **Web Analytics / Beacon:** CSP trong `middlewares/security.go` đã cho phép `static.cloudflareinsights.com` — tương thích với một số cấu hình analytics Cloudflare.
- **Logpush** (nếu dùng): hữu ích để phân tích 429, WAF block, và path bị abuse.

## 10. Checklist triển khai

- [ ] DNS proxy bật, SSL Full (strict), TLS tối thiểu phù hợp.
- [ ] WAF managed + custom rule (chặn method không GET trên `/api/sites/*`, trừ xử lý CORS `OPTIONS`).
- [ ] Rate limiting trên Cloudflare cho `/api/sites/*`; đối chiếu với 120/phút ở origin.
- [ ] Cache rules: theo query string; không gộp nhầm `lang` / filter.
- [ ] Bot protection bật mức phù hợp; allowlist nếu cần.
- [ ] Firewall origin: chỉ IP Cloudflare.
- [ ] (Khuyến nghị) Cấu hình ứng dụng nhận đúng IP client sau CDN để Redis rate limit và log chính xác.
- [ ] Giám sát Redis và tỷ lệ 429 từ origin khi traffic tăng.

---

## Sơ đồ luồng (tham khảo)

```mermaid
flowchart LR
  Client[Client] --> CF[Cloudflare]
  CF --> Origin[backend-ui_Gin]
  Origin --> Redis[(Redis_ratelimit)]
  Origin --> DB[(Database)]
```

*Tài liệu phản ánh hành vi tại thời điểm viết; khi đổi route hoặc middleware trong code, cần cập nhật lại checklist và số liệu giới hạn.*
