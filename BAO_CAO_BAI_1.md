# Bài 1: Phân tích cấu hình Thymeleaf ViewResolver

## Lỗi trong cấu hình giả

Đoạn cấu hình sai:

```java
resolver.setPrefix("/WEB-INF/views");
resolver.setSuffix(".jsp");
```

Các điểm sai:

1. Sai thư mục chứa template. Theo yêu cầu, Thymeleaf phải đọc template từ `/WEB-INF/templates/`, không phải `/WEB-INF/views`.
2. Sai phần mở rộng file. Thymeleaf dùng template HTML nên suffix phải là `.html`, không phải `.jsp`.
3. Prefix nên kết thúc bằng `/` để khi ghép với view name không bị sai đường dẫn.

## Cấu hình đúng

```java
resolver.setPrefix("/WEB-INF/templates/");
resolver.setSuffix(".html");
resolver.setTemplateMode(TemplateMode.HTML);
resolver.setCharacterEncoding("UTF-8");
```

File triển khai chính:

```text
src/main/java/com/restaurant/bai1/WebConfig.java
```
