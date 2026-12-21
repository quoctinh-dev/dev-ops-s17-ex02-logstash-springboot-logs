# dev-ops-s17-ex02-logstash-springboot-logs

## 1. Mục tiêu bài tập
Cấu hình file `logstash.conf` để Logstash tiếp nhận luồng log định dạng JSON gửi qua TCP ở cổng `5000` từ backend StoreX (Logback) và đẩy dữ liệu có cấu trúc sang Elasticsearch.

## 2. Nguyên nhân lỗi và cách xử lý
- **Nguyên nhân:** Luồng log từ Logback gửi qua TCP ở cổng `5000` ở dạng JSON từng dòng, nhưng input TCP mặc định dùng `codec => plain` (hoặc thiếu cấu hình codec phù hợp), khiến Logstash coi toàn bộ dòng JSON như một chuỗi văn bản thô trong trường `message` hoặc gặp lỗi parse khi xử lý.
- **Cách xử lý:** Thêm `codec => json_lines` vào khối `input { tcp { port => 5000 ... } }` để Logstash đọc theo từng dòng kết thúc bằng xuống dòng và giải mã JSON thành các trường có cấu trúc trước khi gửi tới `http://elasticsearch:9200`.

## 3. Hướng dẫn chạy và kiểm tra thử nghiệm
Khởi chạy Logstash trỏ tới file cấu hình:
```bash
logstash -f logstash.conf
```

Gửi thử một bản tin JSON qua TCP cổng `5000` (ví dụ bằng `nc` trên Linux/macOS hoặc PowerShell/WSL):
```bash
printf '{"service":"storex-backend","level":"INFO","message":"Order created","orderId":101}\n' | nc localhost 5000
```

Kiểm tra dữ liệu đã vào Elasticsearch (nếu Elasticsearch đang chạy tại `http://localhost:9200`):
```bash
curl -s "http://localhost:9200/storex-logs-*/_search?pretty"
```

