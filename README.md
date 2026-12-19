# Course Distiller

**English** | [Tiếng Việt](README.vi.md)

Course Distiller is a Python command-line tool that turns a folder of course files into written study notes. It transcribes video and audio on your own machine, extracts text from documents, slides, notebooks, code and images, then asks a language model to write a note for each lesson and six course-level summaries. The result is a set of Markdown files and a simple HTML site.

It is for people who download or record courses, do not have time to watch everything, and are comfortable with a terminal. The generated notes are in Vietnamese, with technical terms kept in English.

> **Status:** early version (0.1.0). Please read [Limitations](#limitations) before running it on a large course, especially if your course relies on PDFs.

## The problem it solves

A course is usually spread over hours of video plus slides, worksheets and code. That makes it hard to search, skim or review. Course Distiller turns the recordings into text and the text into structured notes, so you can see what a course covers, decide which lessons to watch in full, and look things up later.

## How it works

There are six stages, split over two commands. `process` needs no language model. `analyze` does.

```mermaid
flowchart LR
    subgraph process
        B[Scan] --> C[Extract]
        C --> D[Normalize]
    end
    subgraph analyze
        E[Analyze lessons] --> F[Synthesize course]
        F --> G[Render]
    end
    A[Course folder] --> B
    D --> E
    G --> H[Markdown and HTML]
```

1. **Scan** finds the files, sorts them by type, and detects chapters and lesson numbers from names such as `01-intro.mp4` or `Module 2`.
2. **Extract** gets the text out of each file. It uses an existing `.srt` or `.vtt` subtitle with the same name as the recording when there is one, and Whisper otherwise.
3. **Normalize** writes one Markdown file per item, with metadata. Each video or audio file becomes a lesson; everything else is stored as supplementary material.
4. **Analyze** sends each lesson to the language model and saves a note: summary, key concepts, detailed notes, examples, things to apply, open questions and links to other lessons.
5. **Synthesize** creates the overview, course map, key concepts, highlights, study guide and open questions.
6. **Render** converts the Markdown notes to HTML pages with a sidebar.

| Input | Extensions | Read with |
|---|---|---|
| Video | `.mp4` `.mkv` `.avi` `.mov` `.webm` `.flv` `.wmv` | faster-whisper |
| Audio | `.mp3` `.wav` `.flac` `.ogg` `.m4a` `.aac` | faster-whisper |
| Documents | `.docx` `.pptx` `.txt` `.md` `.rst` (`.pdf`: see [Limitations](#limitations)) | python-docx, python-pptx, plain text |
| Images | `.png` `.jpg` `.jpeg` `.gif` `.bmp` `.webp` `.tiff` | Tesseract OCR (English and Vietnamese) |
| Notebooks | `.ipynb` | nbformat |
| Code and data | `.py` `.js` `.ts` `.java` `.sql` `.html` `.json` and others listed in [`config.py`](config.py) | plain text |

## Requirements

- **Python 3.12 or newer.** The code uses f-string syntax that older versions reject.
- **A language model**, only for `analyze`: either [Ollama](https://ollama.com/) running locally, or any server with an OpenAI-compatible chat completions API.
- **[Tesseract](https://github.com/tesseract-ocr/tesseract)** with the `eng` and `vie` language data, only if you want text from images.
- **[FFmpeg](https://ffmpeg.org/)** on your `PATH`, only to resume a transcription that was interrupted partway through a file.

Whisper model files are downloaded the first time you use each model size.

## Installation

```bash
git clone https://github.com/iamHTV/course-distiller.git
cd course-distiller
python -m venv venv
```

Activate the environment:

```bash
# Windows PowerShell
venv\Scripts\Activate.ps1

# macOS / Linux
source venv/bin/activate
```

Install the packages. The repository has no `requirements.txt` yet, so list them directly:

```bash
pip install faster-whisper "av<19" pymupdf python-docx python-pptx pytesseract Pillow nbformat chardet click markdown psutil
```

The `av<19` pin matters: PyAV 19 removed an argument that faster-whisper 1.2.1 still uses, and every transcription fails without the pin.

If you plan to use Ollama, download the default model:

```bash
ollama pull qwen2.5:14b
```

## Quick start

Put the path in quotes if it contains spaces.

```bash
# 1. See what the tool finds. Nothing is written.
python cli.py scan "path/to/course"

# 2. Extract and transcribe. Run it twice (see the note below).
python cli.py process "path/to/course"
python cli.py process "path/to/course"

# 3. Write the notes, with Ollama running.
python cli.py analyze "path/to/course"
```

Then open `path/to/course/_distilled/html/index.html` in a browser.

**Why twice?** On the first run, each newly transcribed file is saved correctly but then reported as failed with the error `'language'`, and is left out of the lessons. The second run finds the saved transcripts and adds them without transcribing again.

## Usage

| Command | What it does | Options |
|---|---|---|
| `scan COURSE_PATH` | Lists files, chapters and lesson order | none |
| `process COURSE_PATH` | Stages 1 to 3 | `--whisper-model` |
| `analyze COURSE_PATH` | Stages 4 to 6; needs `process` first | `--llm`, `--llm-model`, `--llm-url`, `--llm-key` |
| `status COURSE_PATH` | Shows which stages have finished | none |

Run `python cli.py COMMAND --help` for the built-in help.

**Choose a Whisper model.** The default is `tiny`, the smallest and least accurate. Larger ones (`base`, `small`, `medium`, `large-v2`, `large-v3`) need more memory and time.

```bash
python cli.py process "path/to/course" --whisper-model small
```

**Use another Ollama model:**

```bash
python cli.py analyze "path/to/course" --llm-model MODEL_NAME
```

**Use OpenAI.** The default model for this provider is `gpt-4o`.

```bash
python cli.py analyze "path/to/course" --llm openai --llm-key YOUR_API_KEY
```

**Use a local OpenAI-compatible server:**

```bash
python cli.py analyze "path/to/course" --llm openai --llm-model MODEL_NAME --llm-url http://localhost:1234/v1
```

With a hosted provider, your lesson transcripts are sent to that provider. With a local model, they stay on your machine.

**Stop and resume.** `process` records its progress after each file, so you can run the same command again after an interruption. Finished files are not read again, even if you change them. Delete the `_distilled` folder to start over.

**Set the spoken language.** Whisper detects it automatically. To fix it, change `WHISPER_LANGUAGE` in [`config.py`](config.py), for example to `"en"` or `"vi"`.

## Output

Everything except transcripts goes into `_distilled` inside the course folder. Transcripts (`.srt` and `.txt`) are saved next to each video or audio file.

```text
your-course/
├── 01-intro.mp4
├── 01-intro.srt                  # transcript with timings
├── 01-intro.txt                  # plain transcript
└── _distilled/
    ├── folder_structure.json     # scan result
    ├── extraction_progress.json  # used to resume
    ├── extracted/                # text from documents, images and code
    ├── normalized/
    │   ├── course.json
    │   ├── lessons/              # one file per video or audio
    │   └── supplementary/        # everything else
    ├── notes/
    │   ├── 00-course-overview.md
    │   ├── 00-course-map.md
    │   ├── 00-key-concepts.md
    │   ├── 00-highlights.md
    │   ├── 00-study-guide.md
    │   ├── 00-questions.md
    │   ├── lessons-index.json
    │   └── lessons/              # one note per lesson
    └── html/
        ├── index.html            # start here
        └── lessons/
```

## Folder structure

```text
course-distiller/
├── cli.py                  # the commands described above
├── config.py               # Whisper settings, file types, AI persona
├── course_distiller/
│   ├── scanner.py          # stage 1
│   ├── extractor.py        # stage 2: one reader per file type
│   ├── batch_extractor.py  # stage 2: queue, memory checks, resume
│   ├── whisper_engine.py   # stage 2: transcription and subtitles
│   ├── normalizer.py       # stage 3
│   ├── analyzer.py         # stage 4
│   ├── synthesizer.py      # stage 5
│   ├── renderer.py         # stage 6
│   └── llm_provider.py     # Ollama and OpenAI-compatible clients
├── docs/                   # early design documents, in Vietnamese
├── ocr_*.py                # separate experiments: OCR for scanned PDFs
├── normalize_ocr.py        # one-off script written for a single course
└── run_*.py                # one-off scripts with fixed paths
```

Use `cli.py` for normal work. The other scripts in the root folder are not connected to it. The documents in [`docs/`](docs/) record the original plan, and some commands and features described there were never built or work differently now.

## Limitations

Problems in the current code:

- **PDF extraction fails.** Every PDF stops with `document closed`. Convert PDFs to `.docx` or `.txt` first.
- **New transcripts need a second `process` run**, as explained in [Quick start](#quick-start).
- **Documents do not reach the notes.** Text from documents, slides, images and code is saved in `normalized/supplementary/`, but `analyze` does not send it to the model. Notes are based on video and audio only.
- **Files with the same name overwrite each other.** `Module 1/01-video.mp4` and `Module 2/01-video.mp4` both become `01-video.md`. Give files unique names before you start.
- **An unreachable model is not reported as a failure.** `analyze` still finishes, and the notes contain `[LLM Error: ...]` instead of content. Check one note before relying on the rest.
- **Some links in the HTML are broken.** From a lesson page, sidebar links do not resolve, and links between lessons point to `.md` files. Return to `index.html` to move around. Mermaid diagrams appear as code.

Limits of the approach:

- Transcription runs on the CPU only. Changing the device in `config.py` has no effect on `process`.
- Spreadsheets such as `.xlsx` are not supported.
- The model receives transcripts without timings. Do not trust timestamps in the notes; use the `.srt` files.
- If a lesson is longer than 80,000 characters, the middle part is left out of the analysis.
- The quality of the notes depends on the transcript and the model. Check important points against the original lesson.

Only process courses you have the right to use, and respect their terms before sharing any output.

## Credits

Built by [iamHTV](https://github.com/iamHTV) with [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and OpenAI's [Whisper](https://github.com/openai/whisper) models, [PyMuPDF](https://github.com/pymupdf/PyMuPDF), [python-docx](https://github.com/python-openxml/python-docx), [python-pptx](https://github.com/scanny/python-pptx), [Tesseract](https://github.com/tesseract-ocr/tesseract), [Ollama](https://ollama.com/), [Click](https://click.palletsprojects.com/) and [Python-Markdown](https://python-markdown.github.io/).

Bug reports and pull requests are welcome in the [issue tracker](https://github.com/iamHTV/course-distiller/issues).
