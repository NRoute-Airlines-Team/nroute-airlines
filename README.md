# NRoute Airlines

NRoute Airlines 是一個面試用的航空公司網站復刻專案，使用 Vue 3、Vite 與 Tailwind CSS 開發。

## Tech Stack

- Vue 3
- Vite
- Tailwind CSS
- Vue Router
- TypeScript / vue-tsc 已安裝，後續可逐步導入

## Project Structure

目前採用 `modules` 作為主要功能分層：

```text
src/
  modules/
    home/
      views/
        HomeView.vue
      components/
  components/
  assets/
  main.js
  style.css
```

- `src/modules/<module>/views/`：模組頁面層級元件
- `src/modules/<module>/components/`：模組專用元件
- `src/components/`：全站共用元件
- `src/assets/`：圖片與靜態資源

## Scripts

```bash
npm install
npm run dev
npm run build
```
