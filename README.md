<img width="192" height="192" alt="icon-192" src="https://github.com/user-attachments/assets/7883ea16-3945-4507-855d-c065fc49c038" />

<img width="300" height="150" alt="icons" src="https://github.com/user-attachments/assets/c0847515-f06f-4279-81b1-3394e2da7f80" />
<img width="512" height="512" alt="icon-512" src="https://github.com/user-attachments/assets/ee475601-b827-4be5-9f06-b773939b3c2a" />
[manifest.json](https://github.com/user-attachments/files/29414160/manifest.json)[sw.js](https://github.com/user-attachments/files/29414179/sw.js)<img width="343" height="361" alt="hero" src="https://github.com/user-attachments/assets/9f9a5602-3102-433a-b4bb-b04738f14d1a" /><img width="77" height="47" alt="vite" src="https://github.com/user-attachments/assets/ffff8d08-c946-48d1-9e37-2295ced9ebf0" />
[index.css](https://github.com/user-attachments/files/29414247/index.css)
[index.html](https://github.com/user-attachments/files/29414292/index.html)[package.json](https://github.com/user-attachments/files/29414303/package.json)[package-lock.json](https://github.com/user-attachments/files/29414311/package-lock.json)[README.md](https://github.com/user-attachments/files/29414313/README.md)[vite.config.js](https://github.com/user-attachments/files/29414316/vite.config.js)import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

// https://vite.dev/config/
export default defineConfig({
  plugins: [react(), tailwindcss()],
})
