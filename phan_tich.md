# Phân tích

`@Before Advice` chỉ chạy trước phương thức gốc, nhưng nếu bên trong advice chỉ dùng `System.out.println()` thì chương trình chỉ in cảnh báo rồi vẫn tiếp tục chạy phương thức gốc.

Việc in log không làm thay đổi luồng thực thi, không dừng chương trình và không chặn lời gọi phương thức.

Muốn ngăn phương thức gốc chạy, advice phải ném ra ngoại lệ như `RuntimeException` hoặc `AccessDeniedException`. Khi ngoại lệ được ném ra, luồng chạy bị ngắt và phương thức `addProduct()` sẽ không được thực thi.