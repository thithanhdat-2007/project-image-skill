# Project Image

Skill tạo và chỉnh ảnh cho Antigravity. Phong cách lấy từ yêu cầu mới nhất hoặc tài liệu mỹ thuật của dự án. Skill dùng OpenAI ImageGen qua Codex CLI và không cần ComfyUI.

## Cài vào dự án

Chạy tại thư mục gốc dự án với Node.js đã cài.

    npx skills add https://github.com/thithanhdat-2007/project-image-skill --skill project-image --agent antigravity --copy -y

Để vẽ, máy cần Python, Codex CLI đã đăng nhập và skill generate2dmedia từ Agent Sprite Forge. Xem phần Quickstart tại https://github.com/0x0funky/agent-sprite-forge#quickstart nếu máy chưa có bộ này.

Mở chat mới trong Antigravity và gọi skill. Ví dụ:

> Dùng project-image tạo một sprite người bán hàng góc nhìn ngang, phong cách pixel art arcade thập niên 1990. Cho mình xem bản nháp trước.

Nếu cài thủ công, chép skills/project-image/SKILL.md vào .agents/skills/project-image/SKILL.md trong dự án.
