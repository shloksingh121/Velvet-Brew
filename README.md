# Velvet Brew ☕

**Good coffee. Better moments.**

Velvet Brew is a modern, responsive café website combining a midnight-inspired visual identity with cinematic animations, interactive menus and a Python-powered backend.

Designed to deliver a premium digital café experience, Velvet Brew brings together elegant typography, immersive photography and fluid interactions.

## Live Website

[Visit Velvet Brew](https://velvet-brew.vercel.app)

## Features

- Midnight and rose-inspired visual identity
- Cinematic scrolling animations
- Interactive parallax effects
- Dynamic 3D hover interactions
- Responsive desktop, tablet and mobile layouts
- Categorized food and beverage menu
- Interactive shopping bag
- Checkout and order management architecture
- Email OTP verification through Resend
- Newsletter registration
- Portable macOS and Windows hosting
- Cloud deployment support through Vercel

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling, responsiveness and animations |
| JavaScript | Dynamic interactions and cart management |
| Python | Backend development |
| Flask | Web application framework |
| SQLite | Local data storage |
| Gunicorn | macOS production server |
| Waitress | Windows-compatible server |
| Resend | Email and OTP services |
| Cloudflare | Tunnel-based hosting |
| Vercel | Cloud deployment |

## Design Philosophy

Velvet Brew follows a modern editorial design approach, combining deep midnight tones, soft rose accents, elegant serif typography and immersive café photography.

The interface emphasizes smooth transitions, intuitive navigation and a consistent visual experience across devices.

## Project Structure

```text
Velvet_Brew/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
├── static/
│   ├── CSS and JavaScript assets
│   └── Images and branding assets
├── cloudflare-worker/
├── portable-one-click.py
├── START-VELVET-BREW-WINDOWS.bat
└── README.md
```

## Local Installation

### Prerequisites

- Python 3.10 or later
- pip
- Git

### Clone the Repository

```bash
git clone https://github.com/shloksingh121/Velvet-Brew.git
cd Velvet-Brew
```

### macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m gunicorn --bind 127.0.0.1:5067 --workers 2 app:app
```

### Windows

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m waitress --listen=127.0.0.1:5067 app:app
```

Open the website at:

```text
http://127.0.0.1:5067
```

## Cloud Deployment

Velvet Brew also supports deployment through Vercel using a cloud-compatible Flask configuration.

The cloud demonstration edition preserves the frontend, menu, animations and shopping bag interactions. Production ordering, email verification and persistent customer storage require additional backend configuration and a durable cloud database.

## Security and Privacy

API keys, environment variables, customer records, local databases and authentication credentials must not be committed to the repository.

Configure sensitive credentials through environment variables.

## Development Goals

- Continuous UI and animation improvements
- Improved accessibility and performance
- Persistent cloud-based data storage
- Enhanced customer account experience
- Reliable cross-platform deployment

## Developer

**Shlok Singh**

Computer Science student and independent software developer with an interest in web development, artificial intelligence, automation and interactive digital experiences.

[GitHub Profile](https://github.com/shloksingh121)

## Acknowledgements

Velvet Brew was developed with AI-assisted development tools, combining human-directed design, implementation, testing and iterative refinement.

---

**Velvet Brew — Crafted for better moments.**
