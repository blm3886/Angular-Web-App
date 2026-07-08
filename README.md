<div align="center">

# 📈 Stock Trading Web App

![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Highcharts](https://img.shields.io/badge/Highcharts-2caffe?style=for-the-badge&logo=highcharts&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

**A mobile-responsive stock-trading web app** — search any company, watch live prices, buy & sell, and explore interactive charts and market data. An Angular single-page front end backed by a Node/Express proxy to the **Finnhub** financial API.

</div>

---

## 🖥️ Screenshots

<p align="center">
<img src="IMG1.png" width="32%" alt="stock details" />
<img src="IMG2.png" width="32%" alt="interactive chart" />
<img src="IMG3.png" width="32%" alt="recommendation trends" />
</p>
<p align="center">
<img src="IMG4.png" width="32%" alt="watchlist" />
<img src="IMG5.png" width="32%" alt="news" />
<img src="IMG6.png" width="32%" alt="peers" />
</p>

**Responsive mobile layout:**

<p align="center">
<img src="pic1.png" width="46%" alt="mobile view" />
<img src="pic2.png" width="46%" alt="mobile view" />
</p>

## ✨ Features

- 🔎 **Search any stock** by ticker symbol and view live company + price details
- 💰 **Buy & sell** stocks and manage a simulated portfolio
- ⭐ **Watchlist** — add companies to Favorites and track their latest prices
- 📰 **Latest news** for the selected company
- 🏢 **Peer companies** discovery
- 📉 **Price charts** — intraday plus an **interactive historical chart** across time ranges (Highcharts)
- 📊 **Recommendation trends** — analyst buy / hold / sell signals
- 📱 **Fully responsive** — adapts cleanly from desktop to mobile

## 🏗️ Architecture

```
┌────────────────────────┐        ┌───────────────────────┐        ┌───────────────┐
│ Angular SPA (frontend) │  HTTP  │ Node/Express (backend │  REST  │  Finnhub API  │
│ Material · Bootstrap · │ ─────► │ proxy — axios / cors) │ ─────► │ (market data) │
│ Highcharts             │ ◄───── │                       │ ◄───── │               │
└────────────────────────┘        └───────────────────────┘        └───────────────┘
```

The Express server keeps the Finnhub API key server-side and forwards requests, so the browser never talks to Finnhub directly.

## 🚀 Getting started

**Prerequisites:** Node.js, Angular CLI (`npm i -g @angular/cli`), and a free [Finnhub API key](https://finnhub.io/).

**1. Backend** (Node/Express proxy)
```bash
cd "Backend."
npm install
# add your Finnhub API key in app.js
npm start          # node app.js
```

**2. Frontend** (Angular)
```bash
cd "FrontEnd_."
npm install
ng serve           # http://localhost:4200
```

## 🛠️ Tech stack

| Layer | Tech |
|-------|------|
| **Frontend** | Angular · Angular Material · ng-bootstrap · Bootstrap · Angular Flex-Layout |
| **Charts** | Highcharts (`highcharts-angular`, `highcharts-indicators`) |
| **Backend** | Node.js · Express · Axios · CORS |
| **Data** | Finnhub financial API |

## 📚 Context

A full-stack web-development project demonstrating an Angular SPA, a Node API proxy, third-party financial-data integration, and interactive data visualization.

---

<div align="center"><sub>Part of <a href="https://github.com/blm3886">@blm3886</a>'s project portfolio.</sub></div>
