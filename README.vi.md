# Course Distiller

[English](README.md) | **Tiếng Việt**

Course Distiller là công cụ dòng lệnh viết bằng Python, biến một thư mục khóa học thành bộ ghi chú để đọc. Công cụ chép lời video và audio ngay trên máy bạn, lấy chữ từ tài liệu, slide, notebook, mã nguồn và ảnh, rồi nhờ mô hình ngôn ngữ viết ghi chú cho từng bài cùng sáu bản tổng hợp cho cả khóa. Kết quả là các file Markdown và một trang HTML đơn giản.

Công cụ dành cho người tải hoặc ghi lại nhiều khóa học, không có thời gian xem hết và quen dùng terminal. Ghi chú được viết bằng tiếng Việt, thuật ngữ chuyên ngành giữ nguyên tiếng Anh.

> **Tình trạng:** bản đầu (0.1.0). Hãy đọc phần [Giới hạn](#giới-hạn) trước khi chạy với khóa học lớn, nhất là khi khóa học dùng nhiều PDF.

## Vấn đề cần giải quyết

Một khóa học thường gồm nhiều giờ video kèm slide, bài tập và mã nguồn, nên rất khó tìm kiếm, đọc lướt hay ôn lại. Course Distiller chuyển phần ghi hình thành chữ, rồi chuyển chữ thành ghi chú có cấu trúc. Nhờ vậy bạn biết khóa học dạy gì, chọn được bài nào nên xem kỹ và tra cứu lại khi cần.

## Cách hoạt động

Quy trình có sáu bước, chia vào hai lệnh. `process` không cần mô hình ngôn ngữ, còn `analyze` thì cần.

```mermaid
flowchart LR
    subgraph process
        B[Quét] --> C[Trích xuất]
        C --> D[Chuẩn hóa]
    end
    subgraph analyze
        E[Phân tích từng bài] --> F[Tổng hợp cả khóa]
        F --> G[Xuất trang]
    end
    A[Thư mục khóa học] --> B
    D --> E
    G --> H[Markdown và HTML]
```

1. **Quét (scan)** tìm file, phân loại, nhận ra chương và số thứ tự bài từ những tên như `01-intro.mp4` hay `Module 2`.
2. **Trích xuất (extract)** lấy chữ từ từng file. Nếu đã có phụ đề `.srt` hoặc `.vtt` trùng tên với video hay audio thì dùng luôn, chưa có thì dùng Whisper.
3. **Chuẩn hóa (normalize)** ghi mỗi mục thành một file Markdown kèm thông tin mô tả. Mỗi file video hoặc audio là một bài học, các file còn lại được lưu làm tài liệu bổ sung.
4. **Phân tích (analyze)** gửi từng bài cho mô hình ngôn ngữ và lưu lại ghi chú: tóm tắt, khái niệm chính, ghi chú chi tiết, ví dụ, việc cần áp dụng, câu hỏi còn mở và liên hệ với bài khác.
5. **Tổng hợp (synthesize)** tạo bản tổng quan, bản đồ khóa học, khái niệm chính, điểm nổi bật, lộ trình học và câu hỏi còn mở.
6. **Xuất trang (render)** chuyển ghi chú Markdown thành các trang HTML có thanh điều hướng bên cạnh.

| Đầu vào | Phần mở rộng | Đọc bằng |
|---|---|---|
| Video | `.mp4` `.mkv` `.avi` `.mov` `.webm` `.flv` `.wmv` | faster-whisper |
| Audio | `.mp3` `.wav` `.flac` `.ogg` `.m4a` `.aac` | faster-whisper |
| Tài liệu | `.docx` `.pptx` `.txt` `.md` `.rst` (`.pdf`: xem [Giới hạn](#giới-hạn)) | python-docx, python-pptx, đọc trực tiếp |
| Ảnh | `.png` `.jpg` `.jpeg` `.gif` `.bmp` `.webp` `.tiff` | Tesseract OCR (tiếng Anh và tiếng Việt) |
| Notebook | `.ipynb` | nbformat |
| Mã nguồn và dữ liệu | `.py` `.js` `.ts` `.java` `.sql` `.html` `.json` và các loại khác ghi trong [`config.py`](config.py) | đọc trực tiếp |

## Yêu cầu

- **Python 3.12 trở lên.** Mã nguồn dùng cú pháp f-string mà các bản cũ hơn không chạy được.
- **Một mô hình ngôn ngữ**, chỉ cần cho `analyze`: [Ollama](https://ollama.com/) chạy trên máy, hoặc bất kỳ máy chủ nào có API chat completions tương thích OpenAI.
- **[Tesseract](https://github.com/tesseract-ocr/tesseract)** kèm dữ liệu ngôn ngữ `eng` và `vie`, chỉ cần khi bạn muốn lấy chữ từ ảnh.
- **[FFmpeg](https://ffmpeg.org/)** có trong `PATH`, chỉ cần để chép lời tiếp một file đang bị ngắt giữa chừng.

File mô hình Whisper được tải về vào lần đầu bạn dùng mỗi cỡ mô hình.

## Cài đặt

```bash
git clone https://github.com/iamHTV/course-distiller.git
cd course-distiller
python -m venv venv
```

Kích hoạt môi trường:

```bash
# Windows PowerShell
venv\Scripts\Activate.ps1

# macOS / Linux
source venv/bin/activate
```

Cài các gói cần thiết. Repo chưa có `requirements.txt` nên cần ghi thẳng tên gói:

```bash
pip install faster-whisper "av<19" pymupdf python-docx python-pptx pytesseract Pillow nbformat chardet click markdown psutil
```

Đừng bỏ phần `av<19`: PyAV 19 đã gỡ một tham số mà faster-whisper 1.2.1 vẫn dùng, nên nếu thiếu phần này thì mọi lần chép lời đều lỗi.

Nếu định dùng Ollama, hãy tải mô hình mặc định:

```bash
ollama pull qwen2.5:14b
```

## Bắt đầu nhanh

Đặt đường dẫn trong dấu ngoặc kép nếu có khoảng trắng.

```bash
# 1. Xem công cụ tìm thấy gì. Bước này không ghi file nào.
python cli.py scan "path/to/course"

# 2. Trích xuất và chép lời. Chạy hai lần (xem giải thích bên dưới).
python cli.py process "path/to/course"
python cli.py process "path/to/course"

# 3. Viết ghi chú, khi Ollama đang chạy.
python cli.py analyze "path/to/course"
```

Sau đó mở `path/to/course/_distilled/html/index.html` bằng trình duyệt.

**Vì sao phải chạy hai lần?** Ở lần đầu, mỗi file vừa chép lời xong vẫn được lưu đúng, nhưng lại bị báo lỗi `'language'` và không được đưa vào danh sách bài học. Lần thứ hai, công cụ tìm thấy bản chép lời đã lưu và thêm vào mà không phải chép lại.

## Cách dùng

| Lệnh | Công dụng | Tùy chọn |
|---|---|---|
| `scan COURSE_PATH` | Liệt kê file, chương và thứ tự bài | không có |
| `process COURSE_PATH` | Bước 1 đến 3 | `--whisper-model` |
| `analyze COURSE_PATH` | Bước 4 đến 6; phải chạy `process` trước | `--llm`, `--llm-model`, `--llm-url`, `--llm-key` |
| `status COURSE_PATH` | Cho biết bước nào đã xong | không có |

Chạy `python cli.py COMMAND --help` để xem hướng dẫn có sẵn.

**Chọn mô hình Whisper.** Mặc định là `tiny`, nhỏ nhất và kém chính xác nhất. Các cỡ lớn hơn (`base`, `small`, `medium`, `large-v2`, `large-v3`) cần nhiều bộ nhớ và thời gian hơn.

```bash
python cli.py process "path/to/course" --whisper-model small
```

**Dùng mô hình Ollama khác:**

```bash
python cli.py analyze "path/to/course" --llm-model MODEL_NAME
```

**Dùng OpenAI.** Mô hình mặc định với lựa chọn này là `gpt-4o`.

```bash
python cli.py analyze "path/to/course" --llm openai --llm-key YOUR_API_KEY
```

**Dùng máy chủ tương thích OpenAI chạy trên máy:**

```bash
python cli.py analyze "path/to/course" --llm openai --llm-model MODEL_NAME --llm-url http://localhost:1234/v1
```

Khi dùng dịch vụ bên ngoài, bản chép lời bài học sẽ được gửi tới nhà cung cấp đó. Khi dùng mô hình chạy trên máy, dữ liệu không rời khỏi máy bạn.

**Dừng và chạy tiếp.** `process` lưu tiến độ sau mỗi file, nên nếu bị ngắt, bạn chỉ cần chạy lại đúng lệnh cũ. File đã xong sẽ không được đọc lại, kể cả khi bạn đã sửa nó. Muốn làm lại từ đầu thì xóa thư mục `_distilled`.

**Đặt ngôn ngữ nói.** Whisper tự nhận diện ngôn ngữ. Muốn cố định, hãy sửa `WHISPER_LANGUAGE` trong [`config.py`](config.py), ví dụ thành `"en"` hoặc `"vi"`.

## Kết quả

Mọi thứ trừ bản chép lời đều nằm trong `_distilled`, bên trong thư mục khóa học. Bản chép lời (`.srt` và `.txt`) được lưu cạnh từng file video hoặc audio.

```text
your-course/
├── 01-intro.mp4
├── 01-intro.srt                  # bản chép lời có mốc thời gian
├── 01-intro.txt                  # bản chép lời dạng chữ thuần
└── _distilled/
    ├── folder_structure.json     # kết quả quét
    ├── extraction_progress.json  # dùng để chạy tiếp
    ├── extracted/                # chữ lấy từ tài liệu, ảnh và mã nguồn
    ├── normalized/
    │   ├── course.json
    │   ├── lessons/              # mỗi video hoặc audio một file
    │   └── supplementary/        # các file còn lại
    ├── notes/
    │   ├── 00-course-overview.md # tổng quan
    │   ├── 00-course-map.md      # bản đồ khóa học
    │   ├── 00-key-concepts.md    # khái niệm chính
    │   ├── 00-highlights.md      # điểm nổi bật
    │   ├── 00-study-guide.md     # lộ trình học
    │   ├── 00-questions.md       # câu hỏi còn mở
    │   ├── lessons-index.json
    │   └── lessons/              # mỗi bài một ghi chú
    └── html/
        ├── index.html            # mở file này trước
        └── lessons/
```

## Cấu trúc thư mục

```text
course-distiller/
├── cli.py                  # các lệnh đã mô tả ở trên
├── config.py               # cấu hình Whisper, loại file, vai trò của AI
├── course_distiller/
│   ├── scanner.py          # bước 1
│   ├── extractor.py        # bước 2: cách đọc từng loại file
│   ├── batch_extractor.py  # bước 2: hàng đợi, kiểm tra bộ nhớ, chạy tiếp
│   ├── whisper_engine.py   # bước 2: chép lời và đọc phụ đề
│   ├── normalizer.py       # bước 3
│   ├── analyzer.py         # bước 4
│   ├── synthesizer.py      # bước 5
│   ├── renderer.py         # bước 6
│   └── llm_provider.py     # kết nối Ollama và API tương thích OpenAI
├── docs/                   # tài liệu thiết kế ban đầu, tiếng Việt
├── ocr_*.py                # thử nghiệm riêng: OCR cho PDF dạng ảnh quét
├── normalize_ocr.py        # script dùng một lần, viết riêng cho một khóa học
└── run_*.py                # script dùng một lần, đường dẫn cố định
```

Khi dùng bình thường, hãy chạy `cli.py`. Các script khác ở thư mục gốc không nối với nó. Tài liệu trong [`docs/`](docs/) ghi lại kế hoạch ban đầu, trong đó có những lệnh và tính năng chưa từng được làm hoặc nay đã khác.

## Giới hạn

Các lỗi trong mã nguồn hiện tại:

- **Chưa đọc được PDF.** File PDF nào cũng dừng với lỗi `document closed`. Hãy chuyển PDF sang `.docx` hoặc `.txt` trước.
- **Bản chép lời mới cần chạy `process` lần thứ hai**, như đã giải thích ở phần [Bắt đầu nhanh](#bắt-đầu-nhanh).
- **Tài liệu chưa được đưa vào ghi chú.** Chữ từ tài liệu, slide, ảnh và mã nguồn được lưu trong `normalized/supplementary/`, nhưng `analyze` không gửi phần này cho mô hình. Ghi chú chỉ dựa trên video và audio.
- **File trùng tên ghi đè lên nhau.** `Module 1/01-video.mp4` và `Module 2/01-video.mp4` đều thành `01-video.md`. Hãy đặt tên file khác nhau trước khi chạy.
- **Không kết nối được mô hình cũng không báo lỗi.** `analyze` vẫn chạy xong, còn ghi chú thì chứa `[LLM Error: ...]` thay cho nội dung. Hãy mở thử một ghi chú trước khi dùng các ghi chú còn lại.
- **Một số liên kết trong HTML bị hỏng.** Từ trang bài học, liên kết ở thanh bên không mở được, còn liên kết giữa các bài lại trỏ tới file `.md`. Hãy quay về `index.html` để chuyển trang. Sơ đồ Mermaid hiện ra dưới dạng mã.

Giới hạn của cách làm:

- Chép lời chỉ chạy bằng CPU. Đổi thiết bị trong `config.py` không có tác dụng với `process`.
- Chưa hỗ trợ bảng tính như `.xlsx`.
- Mô hình nhận bản chép lời không có mốc thời gian. Đừng tin các mốc thời gian trong ghi chú, hãy xem file `.srt`.
- Bài dài hơn 80.000 ký tự sẽ bị bỏ phần giữa khi phân tích.
- Chất lượng ghi chú phụ thuộc vào bản chép lời và mô hình. Hãy đối chiếu những ý quan trọng với bài học gốc.

Chỉ xử lý khóa học mà bạn có quyền sử dụng, và tuân theo điều khoản của khóa học trước khi chia sẻ kết quả.

## Ghi công

Dự án do [iamHTV](https://github.com/iamHTV) xây dựng, sử dụng [faster-whisper](https://github.com/SYSTRAN/faster-whisper) và các mô hình [Whisper](https://github.com/openai/whisper) của OpenAI, [PyMuPDF](https://github.com/pymupdf/PyMuPDF), [python-docx](https://github.com/python-openxml/python-docx), [python-pptx](https://github.com/scanny/python-pptx), [Tesseract](https://github.com/tesseract-ocr/tesseract), [Ollama](https://ollama.com/), [Click](https://click.palletsprojects.com/) và [Python-Markdown](https://python-markdown.github.io/).

Báo lỗi và đóng góp mã nguồn tại [trang issue](https://github.com/iamHTV/course-distiller/issues).
