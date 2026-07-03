# LABOR-SAVING Vietnam — Cloudflare Pages Deployment
# Triển khai trang web máy trợ lực khí nén cho thị trường Việt Nam

## Cấu trúc thư mục
```
vietnam-site/
├── index.html          # Trang chính (SEO/GEO tối ưu, vi+en)
├── sitemap.xml         # Sitemap cho Google + Cốc Cốc
├── robots.txt          # Hướng dẫn crawl bot
├── manifest.json       # PWA Manifest
├── _headers            # Cloudflare security headers
├── logo.png            # Logo hiển thị và Schema
├── favicon-*.png       # Favicon
├── apple-touch-icon.png# iOS icon
├── icon-*.png          # PWA icons
└── images/             # Thư mục ảnh sản phẩm
```

## Tính năng SEO/GEO đã tích hợp

### SEO On-Page
- ✅ Title tag tối ưu (có từ khóa chính "máy trợ lực khí nén")
- ✅ Meta description hấp dẫn, chứa từ khóa
- ✅ Heading structure (H1-H3) rõ ràng
- ✅ Alt text cho tất cả ảnh
- ✅ Semantic HTML5 (article, nav, section, footer)
- ✅ Internal linking giữa các section

### Schema.org Structured Data
- ✅ Organization (với contactPoint, sameAs)
- ✅ WebSite (với SearchAction)
- ✅ Product (2 sản phẩm chính với offers)
- ✅ BreadcrumbList
- ✅ FAQPage (4 câu hỏi thường gặp)

### GEO Tags
- ✅ geo.region = VN
- ✅ geo.placename = Vietnam
- ✅ geo.country = VN
- ✅ ICBM coordinates
- ✅ targetCountry = VN

### Multi-language
- ✅ hreflang vi (primary)
- ✅ hreflang en (alternate)
- ✅ hreflang x-default
- ✅ canonical URL

### Social / Open Graph
- ✅ og:type, og:site_name, og:title, og:description
- ✅ og:image (1200x630)
- ✅ og:locale = vi_VN
- ✅ Twitter Card (summary_large_image)

### Technical
- ✅ robots meta (index, follow)
- ✅ responsive mobile-first design
- ✅ lazy loading images
- ✅ Font preconnect
- ✅ PWA manifest
- ✅ Fast loading (no framework, vanilla)

### Vietnam Market
- ✅ Cốc Cốc bot trong robots.txt
- ✅ WeChat integration (social + contact) — số 13390123916
- ✅ Import process section (nhập khẩu)
- ✅ Vietnam shipping info (Hải Phòng, TP.HCM, Lạng Sơn, Lào Cai)
- ✅ Vietnamese phone format hint
- ✅ "Hỗ trợ tiếng Việt" messaging

## Các bước triển khai lên Cloudflare Pages

1. **Tạo repository trên GitHub** (public hoặc private)
   ```
   git init
   git add .
   git commit -m "LABOR-SAVING Vietnam site v1"
   git remote add origin https://github.com/YOUR_USER/labor-saving-vn.git
   git push -u origin main
   ```

2. **Đăng nhập Cloudflare Dashboard**
   https://dash.cloudflare.com/

3. **Workers & Pages > Pages > Create a project > Connect to Git**
   - Chọn repository vừa tạo
   - Build command: (để trống - static site)
   - Build output directory: /
   - Deploy

4. **Cấu hình custom domain** (tên miền .vn)
   - Pages > project > Custom domains
   - Thêm labor-saving.vn (hoặc domain .vn của bạn)
   - Cập nhật DNS nameservers về Cloudflare

5. **Submit sitemap**
   - Google Search Console: https://search.google.com/search-console
   - Cốc Cốc Webmaster: https://coccoc.com/webmaster

## Biến cần điều chỉnh trước khi deploy

1. **Domain**: `labor-saving.vn` → domain thực tế của bạn
2. **Images**: Ảnh sản phẩm đã được chuẩn bị sẵn trong `images/`. Nếu muốn thay ảnh khác:
   - `product-showcase.jpg` (ảnh tổng quan sản phẩm)
   - `pneumatic-manipulator.jpg` (ảnh máy trợ lực)
   - `balance-arm.jpg` (ảnh cánh tay cân bằng)
   - `custom-solution.jpg` (ảnh giải pháp tùy chỉnh)
   - `og-vi.jpg` (ảnh Open Graph 1200x630)
   - `logo.png` (logo 300x60)
   - `favicon-*.png`, `apple-touch-icon.png`, `icon-*.png`
3. **Formspree**: `https://formspree.io/f/mzdldnkj` → form ID của bạn
4. **Meta descriptions**: Tối ưu thêm nếu cần
## Danh sách ảnh đã chuẩn bị

| Ảnh | Nguồn |
|---|---|
| `pneumatic-manipulator.jpg` | image (1).png — ảnh sản phẩm chính |
| `balance-arm.jpg` | 01a3ec67e3e8079e90c3d2956ab0bbbe.jpg — cắt nửa phải catalog |
| `product-showcase.jpg` | bb47b3df665e13c27475600ccb66eabb.jpg — ảnh triển lãm demo |
| `custom-solution.jpg` | 7bae48de60ff5c962342ead8336c072b.jpg — ảnh triển lãm tư vấn |
| `og-vi.jpg` | Tự động tạo từ text |
| `logo.png`, favicon, icons | Tự động tạo từ text |
