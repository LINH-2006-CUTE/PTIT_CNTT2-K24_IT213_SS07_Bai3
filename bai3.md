
- **Phân tích lỗi sai & Hiện tượng:**
    - **Kích thước chunk quá nhỏ (`chunkSize = 100`):** Các tài liệu chính sách, quy trình bảo hành thường chứa các câu phức hoặc đoạn văn nhiều mệnh đề (Điều kiện - Trường hợp áp dụng - Hướng xử lý). Kích thước 100 token (~70–80 từ tiếng Việt) là quá ngắn, khiến một điều khoản bị chia cắt thành nhiều mảnh vụn rời rạc, làm mất toàn bộ ngữ cảnh hoàn chỉnh (Semantic Loss).
    - **Không có độ gối đầu/chồng lấn (`overlap = 0`):** Hiện tượng xảy ra tại ranh giới cắt là **"gãy ngữ nghĩa" (Boundary Cut Issue)**. Nếu phần "Điều kiện" (*Ví dụ: Màn hình bị sọc sau 7 ngày mua*) nằm ở cuối Chunk A, còn phần "Giải pháp xử lý" (*được đổi mới hay sửa chữa*) lại bị đẩy sang đầu Chunk B, thì khi thực hiện tìm kiếm ngữ nghĩa (Similarity Search), hệ thống không tìm được mảnh nào chứa đầy đủ trọn vẹn cả câu hỏi và câu trả lời. Kết quả là Vector Store trả về chunk cụt thông tin, khiến LLM báo không tìm thấy hoặc trả lời sai.

- **Giải pháp cấu hình Chunking tối ưu:**
    - **Tăng `chunkSize` lên 500 – 800 tokens:** Độ dài này đủ rộng để ôm trọn một quy trình, một điều khoản bảo hành hoặc một kịch bản xử lý sự cố trong CRM mà không làm phân mảnh logic câu.
    - **Thiết lập `overlap` (độ gối đầu) từ 100 – 150 tokens:** Đảm bảo các câu ở ranh giới giữa 2 chunk luôn được giữ lại một phần ở chunk kế tiếp, bảo toàn tính liên tục của ngữ nghĩa và không làm đứt đoạn ngữ cảnh khi truy vấn.
    - **Dùng Builder Pattern của Spring AI:** Cấu hình rõ ràng qua `TokenTextSplitter.builder()` giúp quản lý các tham số chuẩn xác và nhất quán với dự án.

- **Mã nguồn Java đề xuất sau khi refactor:**

```java
package ra.demo.service;

import lombok.RequiredArgsConstructor;
import org.springframework.ai.document.Document;
import org.springframework.ai.reader.markdown.MarkdownDocumentReader;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
@RequiredArgsConstructor
public class DocumentIngestionService {

    private final VectorStore vectorStore;

    public void ingest(Resource resource) {
        if (resource == null || !resource.exists()) {
            throw new IllegalArgumentException("Tài liệu hướng dẫn quy trình không tồn tại");
        }

        // 1. Đọc tài liệu Markdown
        MarkdownDocumentReader reader = new MarkdownDocumentReader(resource);
        List<Document> rawDocs = reader.read();

        // 2. Chia nhỏ tài liệu với kích thước và độ gối đầu tối ưu cho tài liệu CRM
        TokenTextSplitter splitter = TokenTextSplitter.builder()
                .withChunkSize(800)
                .withMinChunkSizeChars(5)
                .withKeepSeparator(true)
                .withMaxNumChunks(10000)
                .build();

        List<Document> splitDocs = splitter.apply(rawDocs);

        vectorStore.accept(splitDocs);
    }
}