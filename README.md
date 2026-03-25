🚀 Interactive 404: Lost in Space
A collection of modern, high-performance 404 error pages for web servers, featuring a built-in JavaScript space-evasion game. Turn your site's "dead ends" into a retention tool. Instead of bouncing, your users will stay to beat their high score.

✨ Features
🕹️ Playable Arcade Game: A high-performance HTML5 Canvas game where users dodge meteors as an astronaut.

🏆 Local High Scores: Uses localStorage to save user records persistently without a database.

🛡️ Power-up System: Includes a shield mechanic to keep gameplay engaging.

🌌 Parallax Starfield: A dynamic, multi-layered background for a modern "deep space" feel.

📱 Fully Responsive: Works perfectly on mobile (touch) and desktop (mouse).

⚡ Zero Dependencies: Written in Vanilla JS and Tailwind CSS (via CDN) for instant loading.

🛠️ Installation & Setup
1. Add to your Server
Upload the 404.html file to your web root (e.g., /var/www/html/).

2. Configure your Web Server
To make this page appear automatically when a link is broken, edit your site configuration:

Bash
sudo nano /etc/nginx/sites-available/default
Add the following lines inside the server { ... } block:

Nginx
# Point 404 errors to our custom game page
error_page 404 /404.html;

location = /404.html {
    root /var/www/html;
    internal;
    access_log off; # Keep logs clean of game sessions
}
3. Restart Nginx
Bash
sudo systemctl restart nginx
📂 Repository Structure
404.html: The main interactive game page.

/assets: (Optional) Static icons or astronaut sprites.

nginx.conf.example: Pre-configured snippet for easy server setup.

🕹️ Controls
Desktop: Use your Mouse to move the astronaut.

Mobile: Touch and Drag to navigate the debris field.

Objective: Collect shields (🛡️) and avoid meteors (☄️).

📝 License
This project is open-source and available under the MIT License.

Contributing
Have a cool idea for a power-up or a different 404 theme?

Fork the repo.

Create your feature branch.

Open a Pull Request!
