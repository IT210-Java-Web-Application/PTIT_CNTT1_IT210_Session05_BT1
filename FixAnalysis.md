# Phân tích lỗi cấu hình Thymeleaf

## Lỗi 1: Sai prefix
- Đang dùng: /WEB-INF/views
- Đúng: /WEB-INF/templates/

→ Thymeleaf mặc định dùng templates

---

## Lỗi 2: Sai suffix
- Đang dùng: .jsp
- Đúng: .html

→ Thymeleaf không xử lý JSP

---

## Lỗi 3 (bonus): Thiếu TemplateEngine + ViewResolver
- Chỉ có TemplateResolver là chưa đủ
- Thiếu 2 bean quan trọng:
    - SpringTemplateEngine
    - ThymeleafViewResolver

→ Hệ thống sẽ không render được

---

## Kết luận
Cần cấu hình đủ 3 thành phần:
1. TemplateResolver → tìm file
2. TemplateEngine → xử lý template
3. ViewResolver → kết nối Spring MVC