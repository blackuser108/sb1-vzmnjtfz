# Gratia Et Vita Portal

Gratia Et Vita giúp học sinh THPT rèn luyện lòng biết ơn qua nhiệm vụ hằng ngày và theo dõi tiến bộ trên dashboard cá nhân. Theo quy trình của dự án, người tham gia đăng nhập, làm khảo sát đầu kỳ rồi khảo sát lại sau mỗi 7 ngày để xem ba chỉ số thay đổi ra sao.

Dự án xuất phát từ nghiên cứu của **Phạm Bảo Như và Huỳnh Kim Nguyên** về lòng biết ơn, hành vi ủng hộ xã hội và vai trò trung gian của ý nghĩa cuộc sống ở học sinh THPT tại Đà Nẵng. [Sơ đồ luồng dữ liệu](#sơ-đồ-luồng-dữ-liệu) · [Chạy thử giao diện](#chạy-thử-giao-diện) · [Bài báo và tài liệu](#bài-báo-và-tài-liệu)

![Trang chủ Gratia Et Vita với nút Bắt đầu nghiên cứu và lối vào chatbot](docs/readme-home.jpg)

## Hành trình của người tham gia

1. **Đăng nhập và làm khảo sát đầu kỳ.** Người tham gia cần có tài khoản để nộp khảo sát. Điểm lần đầu của ba chỉ số — lòng biết ơn, hành vi ủng hộ xã hội và ý nghĩa cuộc sống — là mốc so sánh.
2. **Làm nhiệm vụ mỗi ngày.** Người tham gia làm nhiệm vụ trên tài khoản của mình, chẳng hạn ghi lại điều mình trân trọng, suy ngẫm về một việc có ý nghĩa hoặc ghi nhận hành động giúp đỡ người khác. Cẩm nang và chatbot hỗ trợ người tham gia khi cần gợi ý thực hành hoặc có thắc mắc về nhiệm vụ.
3. **Khảo sát lại sau mỗi 7 ngày.** Theo lịch của chương trình, người tham gia được yêu cầu làm lại cùng bài khảo sát. Kết quả được lưu theo tài khoản để so với mốc đầu kỳ và những lần trước.
4. **Xem tiến độ trên dashboard.** Biểu đồ khảo sát đặt kết quả từng lần đo trên cùng trục thời gian. Các biểu đồ nhiệm vụ giúp người tham gia xem mình đã thực hành ra sao giữa hai lần đo.

## Đọc kết quả trên dashboard

| Dữ liệu | Cách đọc |
| --- | --- |
| **Điểm khảo sát** theo từng lần nộp | So cùng một chỉ số giữa các lần đo để thấy mức tăng, giảm hoặc ổn định. Ba chỉ số đến từ thang đo lòng biết ơn (GQ-6), hành vi ủng hộ xã hội (PSA) và ý nghĩa cuộc sống (MLQ). |
| **Điểm nhiệm vụ hằng ngày** | Xem xu hướng của lòng biết ơn và ý nghĩa cuộc sống trong quá trình thực hành. |
| **Hành vi được ghi nhận trong 7 ngày gần nhất** | Xem những hành vi giúp đỡ nào được người tham gia ghi nhận thường xuyên hơn. |

Ví dụ, nếu điểm lòng biết ơn từ **4,2** ở lần đầu lên **4,8** ở lần sau, mức thay đổi quan sát được là **+0,6 điểm**. Đây là số minh họa. Khi đánh giá giải pháp, mức thay đổi trước và sau là một chỉ dấu về tiến bộ của người tham gia. Kết luận về hiệu quả còn phụ thuộc vào thiết kế nghiên cứu. [Cách tính điểm khảo sát](src/pages/Survey.tsx) · [Dữ liệu dashboard](src/pages/Dashboard.tsx)

## Hệ thống lưu và hiển thị dữ liệu thế nào?

| Thành phần | Vai trò |
| --- | --- |
| React, TypeScript, Vite và Tailwind CSS | Hiển thị khảo sát, bài tập hằng ngày, cẩm nang và bài báo. Dashboard dùng Recharts để vẽ biểu đồ. |
| Supabase Auth và PostgreSQL | Xác thực tài khoản. Backend thu thập và lưu câu trả lời, điểm khảo sát và thời điểm nộp trong `survey_responses`. Bài tập, phản hồi và điểm hằng ngày được lưu theo tài khoản để dựng dashboard. |
| Supabase Edge Functions | Tra cứu tài liệu cho chatbot, chấm một số bài tập hằng ngày và tải cẩm nang. |

### Chatbot và chấm điểm bằng AI

Backend tra cứu tài liệu đã lưu, gồm cơ sở lý thuyết và câu hỏi thường gặp, rồi gửi nội dung liên quan cùng câu hỏi tới dịch vụ AI. API key dùng để xác thực các yêu cầu từ backend. Chatbot dựa trên tài liệu để giải đáp, đưa ra gợi ý thực hành và hỗ trợ người tham gia trong phạm vi **lòng biết ơn, ý nghĩa cuộc sống và hành vi ủng hộ xã hội**.

Khi người tham gia nộp bài viết về lòng biết ơn hoặc ý nghĩa cuộc sống, backend gọi AI để chấm theo tiêu chí của bài tập. Dashboard dùng các điểm này để hiển thị tiến độ thực hành. [Mã tra cứu và trả lời](supabase/functions/chat/index.ts) · [Mã chấm điểm nhiệm vụ](supabase/functions/score-daily-tasks/index.ts)

### Sơ đồ luồng dữ liệu

```mermaid
flowchart TD
    User["Người tham gia"] --> Auth["Đăng nhập · Supabase Auth"]
    Auth --> Survey["Nộp khảo sát"]
    Auth --> Tasks["Làm nhiệm vụ hằng ngày"]

    Survey --> Surveys[("Câu trả lời và điểm khảo sát")]
    Surveys --> Dashboard["Dashboard cá nhân"]

    Tasks --> Responses[("Tiến độ và phản hồi hằng ngày")]
    Responses --> Dashboard
    Tasks --> Score["Backend gọi AI để chấm bài viết"]
    Score --> Scores[("Điểm hằng ngày")]
    Scores --> Dashboard

    Tasks -. "Mốc 7 ngày theo quy trình" .-> Repeat["Làm lại cùng bài khảo sát"]
    Repeat -.-> Survey

    User --> Chat["Hỏi chatbot"]
    Chat --> ChatFn["Edge Function chat"]
    ChatFn <-->|Tra cứu| Knowledge[("Tài liệu và câu hỏi thường gặp")]
    ChatFn <-->|Gửi câu hỏi và ngữ cảnh| AI["Dịch vụ AI"]
    ChatFn --> Reply["Giải đáp và gợi ý trong phạm vi dự án"]
```

Dashboard đọc dữ liệu theo tài khoản để vẽ biểu đồ. Kết quả khảo sát dùng để so sánh ba chỉ số qua các lần đo, còn phản hồi và điểm nhiệm vụ cho thấy diễn biến trong tuần. Nét đứt biểu thị bước khảo sát lại theo quy trình 7 ngày của dự án.

**Đối chiếu với mã trên GitHub.** Theo mô tả vận hành của dự án, chatbot sử dụng Groq Auto. Trong mã nguồn tại `34b346f`, Edge Function `chat` gọi Hive. Mã có vòng lặp 7 ngày cho một phần câu hỏi bài tập và biểu đồ khảo sát nhiều lần, nhưng chưa thấy logic tự yêu cầu làm lại khảo sát sau mỗi 7 ngày. Ở bản này, khách có thể mở màn hình khảo sát. [Chính sách lưu kết quả](supabase/migrations/20251227185404_create_three_part_survey_system.sql) yêu cầu tài khoản đã xác thực và chỉ cho đọc kết quả của chính tài khoản đó.

## Chạy thử giao diện

Cần Git, Node.js và npm. Quick Start đã được thử trên Windows với Node.js 24.22.3 và npm 12.2.1.

```bash
git clone https://github.com/blackuser108/sb1-vzmnjtfz.git
cd sb1-vzmnjtfz
npm ci
```

Tạo `.env` cạnh `package.json`. Hai giá trị sau đủ để mở các trang đọc nội dung tại máy khi chưa kết nối Supabase:

```dotenv
VITE_SUPABASE_URL=http://127.0.0.1:54321
VITE_SUPABASE_ANON_KEY=local-preview-placeholder
```

```bash
npm run dev
```

Mở địa chỉ Vite in ra, mặc định là [http://localhost:5173/](http://localhost:5173/). Với cấu hình mẫu, hãy thử mở **Trang chủ**, **Bài báo KH** và **Cẩm nang**. Các thao tác ghi dữ liệu, chat và tải tệp cần môi trường Supabase hoạt động.

### Chạy backend Supabase cục bộ

Dùng một môi trường thử nghiệm riêng có [Supabase CLI và Docker](https://supabase.com/docs/guides/local-development). Quy trình dưới đây giữ nguyên mã nguồn và chỉ chép cấu hình, Edge Functions và migration cần thiết sang thư mục mới.

Ba migration có mã 20260106063550, 20260107161144 và 20260107162630 chèn hoặc viết lại dữ liệu của tài khoản mẫu. Trên PostgreSQL thử nghiệm với lược đồ Auth mô phỏng, tệp đầu tiên báo lỗi khóa ngoại 23503 vì tài khoản mẫu chưa tồn tại. Khi bỏ ba tệp đó khỏi bản sao, các migration còn lại chạy thành công và vẫn tạo 32 câu khảo sát cùng 57 câu nhiệm vụ. Kết quả này kiểm tra lớp SQL. Các bước Supabase Auth và Edge Functions dưới đây chưa được chạy đầu cuối.

1. Tạo bản sao backend. Chạy đoạn sau trong PowerShell tại thư mục gốc của repo.

   ```powershell
   $gratiaBackend = Join-Path ([System.IO.Path]::GetTempPath()) ("gratia-" + [guid]::NewGuid())
   $gratiaSupabase = Join-Path $gratiaBackend "supabase"
   $gratiaMigrations = Join-Path $gratiaSupabase "migrations"

   New-Item -ItemType Directory -Path $gratiaMigrations -Force | Out-Null
   Copy-Item -LiteralPath ".\supabase\config.toml" -Destination $gratiaSupabase
   Copy-Item -LiteralPath ".\supabase\functions" -Destination $gratiaSupabase -Recurse
   Get-ChildItem -LiteralPath ".\supabase\migrations" -Filter "*.sql" -File |
     Where-Object Name -NotMatch "^(20260106063550|20260107161144|20260107162630)_" |
     Copy-Item -Destination $gratiaMigrations
   ```

2. Nếu cần thử chatbot và chấm nhiệm vụ, đặt biến `HIVE_API_KEY` trong tệp `supabase/functions/.env` của **bản sao backend** trước khi khởi động. Đây là khóa cho mã đang có trong repo. Tệp `.env` ở gốc repo dành cho giao diện và chỉ chứa URL cùng khóa công khai. [Cách Supabase nạp biến cho Edge Functions](https://supabase.com/docs/guides/functions/secrets)
3. Khởi động backend trong cùng cửa sổ PowerShell và xem URL API cùng khóa `ANON_KEY`.

   ```powershell
   npx --yes supabase@2.118.0 start --workdir $gratiaBackend
   npx --yes supabase@2.118.0 status -o env --workdir $gratiaBackend
   ```

4. Thay `VITE_SUPABASE_URL` và `VITE_SUPABASE_ANON_KEY` trong `.env` ở gốc repo bằng URL API và khóa `ANON_KEY` của stack vừa khởi động. Chạy lại `npm run dev` để Vite nạp cấu hình.
5. Tạo một tài khoản thử, xác nhận email nếu được yêu cầu rồi đăng nhập. Nộp một bài khảo sát và mở dashboard để kiểm tra lần đo đầu tiên. Hoàn thành một nhiệm vụ rồi tải lại trang để kiểm tra dữ liệu đã lưu. Khi có khóa Hive, có thể thử chatbot và phần chấm nhiệm vụ. Cẩm nang phụ thuộc vào quyền truy cập tệp trên Google Drive.

Để nạp nội dung cho chatbot trên stack cục bộ, chạy `npm run import-knowledge` và `npm run import-tutor-knowledge` từ gốc repo. Hai script đọc `.env` và gửi dữ liệu đến các hàm nhập tương ứng. Kiểm tra URL trong `.env` trước khi chạy để dữ liệu đi đúng môi trường thử nghiệm. Đọc log từng mục để xác nhận `Imported`. Dòng `Import completed!` vẫn xuất hiện khi một số mục nhập lỗi. [Script nhập dữ liệu](scripts/)

Giao diện gọi trực tiếp các [Edge Function](supabase/functions/). `npm run serve` khởi động endpoint Express riêng tại `/api/chat`.

### Lệnh kiểm tra

| Lệnh | Kết quả trên bản clone |
| --- | --- |
| `npm ci` | Cài thư viện thành công. |
| `npm run dev` | Đã mở Trang chủ, Bài báo KH và Cẩm nang trong Chrome với cấu hình mẫu. |
| `npm run build` | Tạo bản build trong `dist/` thành công. |
| `npm run typecheck` | Còn lỗi TypeScript trong mã hiện tại, gồm lỗi kiểu dữ liệu ở `DailyTasks.tsx` và `Dashboard.tsx`. |

## Bài báo và tài liệu

- **Bài báo nghiên cứu** · [Bản PDF trên Google Drive](https://drive.google.com/file/d/1KBfMzUBWzE3Y8y5_siMoBW41wReANhOB/view?usp=sharing) · [Trang tạp chí](https://rajournals.in/index.php/rajar/article/view/1785)
- **Nội dung bài báo trong ứng dụng** · [Văn bản, bảng và hình](public/research%20report/) · [Hướng dẫn cập nhật](RESEARCH_PAPER_SETUP.md)
- **Mã nguồn** · [Mở trên StackBlitz](https://stackblitz.com/~/github.com/blackuser108/sb1-vzmnjtfz)
