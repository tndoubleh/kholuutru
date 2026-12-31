# 100 Repo GitHub Nên Lưu (Bộ Tài Nguyên Open-Source & AI)

Danh mục tổng hợp 100 dự án mã nguồn mở tinh gọn theo 10 nhóm chuyên sâu — đồng bộ và lưu trữ trên tài khoản GitHub `tndoubleh` để tiện tra cứu và dùng trên mọi thiết bị.

## Phân loại nhanh khi dùng với Antigravity

| Loại công cụ | Cách sử dụng | Ví dụ |
| :--- | :--- | :--- |
| **Plugin / Skills gắn trực tiếp vào Antigravity** | Cài vào `~/.gemini/config/plugins/` hoặc từ Marketplace | Nhóm 9 (`81–89`), plugin `Figma`, `n8n` |
| **Dịch vụ tự host (Server / Docker)** | Cài 1 lần trên máy chủ/desktop, máy khác kết nối qua LAN/Tailscale/API/MCP | `n8n`, `Dify`, `Open WebUI`, `AnythingLLM`, `Directus`, `Odoo`, `Twenty`, `Nextcloud`, `Stirling-PDF`, `Paperless-ngx`, `Uptime Kuma` |
| **Ứng dụng / AI chạy cục bộ** | Cài độc lập trên từng máy tùy cấu hình GPU | `Ollama`, `ComfyUI`, `Fooocus`, `Whisper`, `FFmpeg`, `MarkItDown`, `Pandoc`, `edge-tts`, `KeePassXC` |

## Mục lục

1. [Nhóm 1: AI Riêng Chạy Trên Máy (01–10)](#nhóm-1-ai-riêng-chạy-trên-máy)
2. [Nhóm 2: Tự Động Hóa (11–20)](#nhóm-2-tự-động-hóa)
3. [Nhóm 3: Dựng Video (21–30)](#nhóm-3-dựng-video)
4. [Nhóm 4: Giọng Đọc và Âm Thanh (31–40)](#nhóm-4-giọng-đọc-và-âm-thanh)
5. [Nhóm 5: Chỉnh Ảnh (41–50)](#nhóm-5-chỉnh-ảnh)
6. [Nhóm 6: Tài Liệu (51–60)](#nhóm-6-tài-liệu)
7. [Nhóm 7: Quản Lý (61–70)](#nhóm-7-quản-lý)
8. [Nhóm 8: Làm Web (71–80)](#nhóm-8-làm-web)
9. [Nhóm 9: Nâng Cấp Claude (81–90)](#nhóm-9-nâng-cấp-claude)
10. [Nhóm 10: Bảo Vệ (91–100)](#nhóm-10-bảo-vệ)

---

## Nhóm 1: AI Riêng Chạy Trên Máy

| # | Tên | Mô tả | Repo |
| :---: | :--- | :--- | :--- |
| 01 | **Ollama** | Chạy mô hình AI ngay trên máy | [ollama/ollama](https://github.com/ollama/ollama) |
| 02 | **Open WebUI** | Giao diện chat như ChatGPT cho cả team | [open-webui/open-webui](https://github.com/open-webui/open-webui) |
| 03 | **AnythingLLM** | Hỏi đáp tài liệu nội bộ | [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) |
| 04 | **Jan** | Ứng dụng chat AI chạy không cần mạng | [janhq/jan](https://github.com/janhq/jan) |
| 05 | **LibreChat** | Một giao diện dùng nhiều mô hình AI | [danny-avila/LibreChat](https://github.com/danny-avila/LibreChat) |
| 06 | **Dify** | Dựng chatbot, trợ lý AI bằng kéo thả | [langgenius/dify](https://github.com/langgenius/dify) |
| 07 | **Lobe Chat** | Giao diện chat AI đẹp, nhiều plugin | [lobehub/lobe-chat](https://github.com/lobehub/lobe-chat) |
| 08 | **llama.cpp** | Chạy AI nhẹ trên cả máy yếu | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) |
| 09 | **RAGFlow** | AI đọc tài liệu phức tạp, bảng biểu | [infiniflow/ragflow](https://github.com/infiniflow/ragflow) |
| 10 | **Khoj** | Trợ lý tìm kiếm trong ghi chú cá nhân | [khoj-ai/khoj](https://github.com/khoj-ai/khoj) |

## Nhóm 2: Tự Động Hóa

| # | Tên | Mô tả | Repo |
| :---: | :--- | :--- | :--- |
| 11 | **n8n** | Nối các phần mềm thành quy trình tự chạy | [n8n-io/n8n](https://github.com/n8n-io/n8n) |
| 12 | **Activepieces** | Tự động hóa kéo thả, dễ cho người mới | [activepieces/activepieces](https://github.com/activepieces/activepieces) |
| 13 | **Windmill** | Tự động hóa cho đội kỹ thuật | [windmill-labs/windmill](https://github.com/windmill-labs/windmill) |
| 14 | **Node-RED** | Nối thiết bị và dịch vụ bằng sơ đồ | [node-red/node-red](https://github.com/node-red/node-red) |
| 15 | **Huginn** | Tác nhân tự theo dõi web và báo tin | [huginn/huginn](https://github.com/huginn/huginn) |
| 16 | **Flowise** | Dựng quy trình AI bằng kéo thả | [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) |
| 17 | **Langflow** | Thiết kế agent AI trực quan | [langflow-ai/langflow](https://github.com/langflow-ai/langflow) |
| 18 | **Browser Use** | Cho AI tự thao tác trình duyệt | [browser-use/browser-use](https://github.com/browser-use/browser-use) |
| 19 | **Playwright** | Tự động hóa thao tác web | [microsoft/playwright](https://github.com/microsoft/playwright) |
| 20 | **Skyvern** | AI tự điền form, thao tác trên web | [Skyvern-AI/skyvern](https://github.com/Skyvern-AI/skyvern) |

## Nhóm 3: Dựng Video

| # | Tên | Mô tả | Repo |
| :---: | :--- | :--- | :--- |
| 21 | **auto-editor** | Tự cắt khoảng lặng | [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor) |
| 22 | **Remotion** | Dựng video bằng code | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) |
| 23 | **MoneyPrinterTurbo** | Từ chủ đề ra video ngắn hoàn chỉnh | [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) |
| 24 | **ShortGPT** | Tự động hóa làm video ngắn | [RayVentura/ShortGPT](https://github.com/RayVentura/ShortGPT) |
| 25 | **VideoLingo** | Phụ đề, dịch và lồng tiếng | [Huanshere/VideoLingo](https://github.com/Huanshere/VideoLingo) |
| 26 | **FFmpeg** | Cắt, ghép, nén, chuyển định dạng | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) |
| 27 | **Shotcut** | Phần mềm dựng video miễn phí | [mltframework/shotcut](https://github.com/mltframework/shotcut) |
| 28 | **Kdenlive** | Dựng video nhiều lớp chuyên nghiệp | [KDE/kdenlive](https://github.com/KDE/kdenlive) |
| 29 | **OBS Studio** | Quay màn hình, livestream | [obsproject/obs-studio](https://github.com/obsproject/obs-studio) |
| 30 | **HandBrake** | Nén video giữ chất lượng | [HandBrake/HandBrake](https://github.com/HandBrake/HandBrake) |

## Nhóm 4: Giọng Đọc và Âm Thanh

| # | Tên | Mô tả | Repo |
| :---: | :--- | :--- | :--- |
| 31 | **VieNeu-TTS** | Giọng đọc tiếng Việt, nhân bản giọng | [pnnbao97/VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) |
| 32 | **viXTTS** | Nhân bản giọng tiếng Việt | [thinhlpg/vixtts-demo](https://github.com/thinhlpg/vixtts-demo) |
| 33 | **Piper** | Đọc văn bản siêu nhẹ, có giọng Việt | [rhasspy/piper](https://github.com/rhasspy/piper) |
| 34 | **edge-tts** | Giọng Hoài My, Nam Minh qua dòng lệnh | [rany2/edge-tts](https://github.com/rany2/edge-tts) |
| 35 | **faster-whisper** | Giọng nói thành chữ, phụ đề | [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) |
| 36 | **WhisperX** | Phụ đề chính xác từng từ | [m-bain/whisperX](https://github.com/m-bain/whisperX) |
| 37 | **Whisper** | Mô hình nhận dạng giọng nói gốc | [openai/whisper](https://github.com/openai/whisper) |
| 38 | **Demucs** | Tách giọng và nhạc nền | [facebookresearch/demucs](https://github.com/facebookresearch/demucs) |
| 39 | **ACE-Step 1.5** | Tạo nhạc, cho phép dùng thương mại | [ace-step/ACE-Step-1.5](https://github.com/ace-step/ACE-Step-1.5) |
| 40 | **Audacity** | Chỉnh sửa âm thanh | [audacity/audacity](https://github.com/audacity/audacity) |

## Nhóm 5: Chỉnh Ảnh

| # | Tên | Mô tả | Repo |
| :---: | :--- | :--- | :--- |
| 41 | **rembg** | Tách nền ảnh tự động | [danielgatis/rembg](https://github.com/danielgatis/rembg) |
| 42 | **IOPaint** | Xóa vật thể, xóa chữ trên ảnh | [Sanster/IOPaint](https://github.com/Sanster/IOPaint) |
| 43 | **Upscayl** | Phóng to ảnh không vỡ | [upscayl/upscayl](https://github.com/upscayl/upscayl) |
| 44 | **ComfyUI** | Xưởng tạo ảnh AI kéo thả | [comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) |
| 45 | **Fooocus** | Tạo ảnh AI đơn giản | [lllyasviel/Fooocus](https://github.com/lllyasviel/Fooocus) |
| 46 | **Real-ESRGAN** | Làm nét, phóng to ảnh | [xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) |
| 47 | **GFPGAN** | Phục hồi khuôn mặt mờ | [TencentARC/GFPGAN](https://github.com/TencentARC/GFPGAN) |
| 48 | **Bringing Old Photos Back to Life** | Phục hồi ảnh cũ | [microsoft/Bringing-Old-Photos-Back-to-Life](https://github.com/microsoft/Bringing-Old-Photos-Back-to-Life) |
| 49 | **DeOldify** | Tô màu ảnh đen trắng | [jantic/DeOldify](https://github.com/jantic/DeOldify) |
| 50 | **Penpot** | Thiết kế banner, giao diện | [penpot/penpot](https://github.com/penpot/penpot) |

## Nhóm 6: Tài Liệu

| # | Tên | Mô tả | Repo |
| :---: | :--- | :--- | :--- |
| 51 | **Stirling-PDF** | Bộ công cụ PDF đầy đủ | [Stirling-Tools/Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) |
| 52 | **MarkItDown** | Chuyển Word, Excel, PDF sang chữ cho AI đọc | [microsoft/markitdown](https://github.com/microsoft/markitdown) |
| 53 | **OCRmyPDF** | Biến PDF scan thành PDF tìm được chữ | [ocrmypdf/OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) |
| 54 | **Tesseract** | Nhận dạng chữ trong ảnh | [tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract) |
| 55 | **Paperless-ngx** | Số hóa và lưu trữ giấy tờ | [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) |
| 56 | **Docling** | Đọc tài liệu phức tạp cho AI | [docling-project/docling](https://github.com/docling-project/docling) |
| 57 | **Pandoc** | Chuyển đổi mọi định dạng văn bản | [jgm/pandoc](https://github.com/jgm/pandoc) |
| 58 | **MinerU** | Trích nội dung PDF chính xác | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) |
| 59 | **ONLYOFFICE** | Bộ văn phòng soạn thảo chung | [ONLYOFFICE/DocumentServer](https://github.com/ONLYOFFICE/DocumentServer) |
| 60 | **SiYuan** | Ghi chú và quản lý kiến thức | [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) |

## Nhóm 7: Quản Lý

| # | Tên | Mô tả | Repo |
| :---: | :--- | :--- | :--- |
| 61 | **Twenty** | CRM quản lý khách hàng | [twentyhq/twenty](https://github.com/twentyhq/twenty) |
| 62 | **Odoo** | Phần mềm quản trị doanh nghiệp | [odoo/odoo](https://github.com/odoo/odoo) |
| 63 | **AppFlowy** | Thay Notion, ghi chú và quản lý việc | [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) |
| 64 | **Plane** | Quản lý dự án, giao việc | [makeplane/plane](https://github.com/makeplane/plane) |
| 65 | **NocoDB** | Biến database thành bảng tính dễ dùng | [nocodb/nocodb](https://github.com/nocodb/nocodb) |
| 66 | **EspoCRM** | CRM gọn nhẹ cho doanh nghiệp nhỏ | [espocrm/espocrm](https://github.com/espocrm/espocrm) |
| 67 | **Cal.com** | Đặt lịch hẹn với khách | [calcom/cal.com](https://github.com/calcom/cal.com) |
| 68 | **Chatwoot** | Gom tin nhắn khách từ nhiều kênh | [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) |
| 69 | **Mattermost** | Nhắn tin nội bộ thay Slack | [mattermost/mattermost](https://github.com/mattermost/mattermost) |
| 70 | **Logseq** | Ghi chú dạng liên kết | [logseq/logseq](https://github.com/logseq/logseq) |

## Nhóm 8: Làm Web

| # | Tên | Mô tả | Repo |
| :---: | :--- | :--- | :--- |
| 71 | **WordPress** | Nền tảng website phổ biến nhất | [WordPress/WordPress](https://github.com/WordPress/WordPress) |
| 72 | **Astro** | Website nhanh, chuẩn SEO | [withastro/astro](https://github.com/withastro/astro) |
| 73 | **Next.js** | Khung làm web hiện đại | [vercel/next.js](https://github.com/vercel/next.js) |
| 74 | **shadcn/ui** | Bộ giao diện đẹp, đồng bộ | [shadcn-ui/ui](https://github.com/shadcn-ui/ui) |
| 75 | **Ghost** | Làm blog, bản tin trả phí | [TryGhost/Ghost](https://github.com/TryGhost/Ghost) |
| 76 | **Umami** | Đo lượt truy cập website | [umami-software/umami](https://github.com/umami-software/umami) |
| 77 | **Plausible** | Thống kê web gọn nhẹ | [plausible/analytics](https://github.com/plausible/analytics) |
| 78 | **Formbricks** | Khảo sát, form thu thập ý kiến | [formbricks/formbricks](https://github.com/formbricks/formbricks) |
| 79 | **Typebot** | Chatbot dạng hội thoại trên web | [baptisteArno/typebot.io](https://github.com/baptisteArno/typebot.io) |
| 80 | **Directus** | Quản lý nội dung cho website | [directus/directus](https://github.com/directus/directus) |

## Nhóm 9: Nâng Cấp Claude

| # | Tên | Mô tả | Repo |
| :---: | :--- | :--- | :--- |
| 81 | **Anthropic Skills** | Bộ skill chính chủ | [anthropics/skills](https://github.com/anthropics/skills) |
| 82 | **Knowledge Work Plugins** | Plugin theo phòng ban | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| 83 | **Superpowers** | Claude làm việc có hệ thống | [obra/superpowers](https://github.com/obra/superpowers) |
| 84 | **Marketing Skills** | Bộ skill marketing | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| 85 | **Remotion Skills** | Claude làm video chuẩn | [remotion-dev/skills](https://github.com/remotion-dev/skills) |
| 86 | **Context Engineering** | Tối ưu ngữ cảnh, tiết kiệm token | [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) |
| 87 | **MCP Servers** | Kho kết nối chính thức | [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) |
| 88 | **Playwright MCP** | Claude điều khiển trình duyệt | [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) |
| 89 | **Figma Context MCP** | Claude đọc file Figma | [GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) |
| 90 | **Hermes Agent** | Agent mã nguồn mở tự học | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) |

## Nhóm 10: Bảo Vệ

| # | Tên | Mô tả | Repo |
| :---: | :--- | :--- | :--- |
| 91 | **Bitwarden** | Quản lý mật khẩu cho cả công ty | [bitwarden/server](https://github.com/bitwarden/server) |
| 92 | **Vaultwarden** | Bản Bitwarden nhẹ tự cài | [dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden) |
| 93 | **KeePassXC** | Lưu mật khẩu trên máy | [keepassxreboot/keepassxc](https://github.com/keepassxreboot/keepassxc) |
| 94 | **Restic** | Sao lưu dữ liệu tự động | [restic/restic](https://github.com/restic/restic) |
| 95 | **BorgBackup** | Sao lưu nén, mã hóa | [borgbackup/borg](https://github.com/borgbackup/borg) |
| 96 | **Syncthing** | Đồng bộ file giữa các máy | [syncthing/syncthing](https://github.com/syncthing/syncthing) |
| 97 | **Nextcloud** | Thay Google Drive tự lưu trữ | [nextcloud/server](https://github.com/nextcloud/server) |
| 98 | **Pi-hole** | Chặn quảng cáo, trang độc hại cả văn phòng | [pi-hole/pi-hole](https://github.com/pi-hole/pi-hole) |
| 99 | **Uptime Kuma** | Báo ngay khi website sập | [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) |
| 100 | **Wazuh** | Giám sát bảo mật hệ thống | [wazuh/wazuh](https://github.com/wazuh/wazuh) |
