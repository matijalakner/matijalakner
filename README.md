<!-- Header -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e293b,100:334155&height=200&section=header&text=Matija%20Lakner&fontSize=50&fontColor=f8fafc&fontAlignY=35&desc=Quantitative%20Finance%20%E2%80%94%20Lab%20Automation%20%E2%80%94%20Image%20Analysis&descSize=16&descAlignY=57&descColor=cbd5e1&animation=fadeIn">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:e2e8f0,50:cbd5e1,100:94a3b8&height=200&section=header&text=Matija%20Lakner&fontSize=50&fontColor=0f172a&fontAlignY=35&desc=Quantitative%20Finance%20%E2%80%94%20Lab%20Automation%20%E2%80%94%20Image%20Analysis&descSize=16&descAlignY=57&descColor=334155&animation=fadeIn" width="100%" alt="Matija Lakner — Quantitative Finance, Lab Automation, Image Analysis">
</picture>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=3000&pause=1500&color=64748B&center=true&vCenter=true&width=640&lines=Trading+analytics+in+Rust%2C+C%2B%2B+and+Python;Market+simulation+and+strategy+backtesting;Drivers+for+scientific+lab+equipment;Line+detection+and+tracking+in+images" alt="Intro">

<img src="https://img.shields.io/badge/Rust-334155?style=flat-square&labelColor=0f172a&logo=rust&logoColor=white" alt="Rust">
<img src="https://img.shields.io/badge/C%2B%2B-334155?style=flat-square&labelColor=0f172a&logo=cplusplus&logoColor=white" alt="C++">
<img src="https://img.shields.io/badge/Python-334155?style=flat-square&labelColor=0f172a&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Platform-Fedora_Linux-334155?style=flat-square&labelColor=0f172a&logo=fedora&logoColor=white" alt="Platform">
<img src="https://komarev.com/ghpvc/?username=matijalakner&style=flat-square&color=334155&label=Views" alt="Profile views">

</div>

<br>

<!-- About -->
<table>
<tr>
<td width="55%" valign="top">

### About

I build numerical and scientific software: quantitative analytics for trading
strategies, a market simulator for paper trading and backtesting, and Python
tools for experimental research.

My current focus is **market-quant**, a dependency-free Rust library for
statistics, risk, forecasting and machine learning, with C, C++ and Python
bindings. It powers **Market model**, my market simulator. Alongside that I
write drivers for lab equipment and image analysis software for research at IJS.

**Currently**
- Developing `market-quant` and the strategies built on it
- Building **Market model**: paper trading and strategy backtesting
- Maintaining lab drivers in `equipment` and `LAB`

</td>
<td width="45%" valign="top">

```rust
struct Matija {
    focus: [&'static str; 3],
    langs: [&'static str; 3],
}

const ME: Matija = Matija {
    focus: [
        "Quantitative finance",
        "Lab automation",
        "Image analysis",
    ],
    langs: ["Rust", "C++", "Python"],
};
```

</td>
</tr>
</table>

<!-- Flagship project -->
### Featured: market-quant

<a href="https://github.com/matijalakner/market-quant"><img src="https://img.shields.io/badge/repo-market--quant-0f172a?style=for-the-badge&logo=github&logoColor=white" alt="market-quant"></a>
<a href="https://github.com/matijalakner/market-quant/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/matijalakner/market-quant/ci.yml?branch=main&style=for-the-badge&label=CI&labelColor=0f172a" alt="CI"></a>
<img src="https://img.shields.io/badge/dependencies-none-334155?style=for-the-badge&labelColor=0f172a" alt="No dependencies">
<img src="https://img.shields.io/badge/license-MIT-334155?style=for-the-badge&labelColor=0f172a" alt="MIT license">

Analytics for trading strategies, written in Rust using only the standard library, with
bindings for C, C++ and Python. About 4,500 lines of Rust, tested in CI across all three
languages.

<table>
  <tr>
    <td width="33%" valign="top"><b>Statistics and risk</b><br><sub>Descriptive statistics, rolling windows, Sharpe, Sortino, drawdown, VaR and CVaR, beta, Kelly, volatility targeting</sub></td>
    <td width="33%" valign="top"><b>Indicators</b><br><sub>SMA, EMA, RSI, MACD, Bollinger, ATR, stochastic, Donchian; streaming and batch</sub></td>
    <td width="33%" valign="top"><b>Forecasting</b><br><sub>AR(p), Holt smoothing, Kalman filter, GARCH(1,1), ADF test, Hurst exponent, cointegration</sub></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><b>Machine learning</b><br><sub>Logistic regression, k-nearest neighbours, k-means++, feature scaling, time-ordered splits</sub></td>
    <td width="33%" valign="top"><b>Neural networks</b><br><sub>Multi-layer perceptron with Adam, mini-batches, weight decay, save and load</sub></td>
    <td width="33%" valign="top"><b>Linear algebra</b><br><sub>Matrix operations, Cholesky, OLS and ridge regression with standard errors</sub></td>
  </tr>
</table>

```python
import quant

r = quant.returns(prices)
print(quant.sharpe(r), quant.max_drawdown(prices))
```

<!-- Other projects -->
### Other Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Market model</b><br>
      <sub>Market simulator with paper trading and strategy backtesting. Strategies can be written in Rust, C++ or Python, with market-quant built in.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/matijalakner/LAB"><b>LAB</b></a><br>
      <sub>Lab equipment drivers and data analysis modules in one repository.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/matijalakner/equipment"><b>equipment</b></a><br>
      <sub>Drivers for ThorLabs hardware, Canon cameras and more, for Fedora Linux.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/matijalakner/LineTracker"><b>LineTracker</b></a><br>
      <sub>Software that follows lines in an image. Developed at IJS.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/matijalakner/line-analysis"><b>line-analysis</b></a><br>
      <sub>Line analysis software for research at IJS.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/matijalakner/traffic-simulator"><b>traffic-simulator</b></a><br>
      <sub>A Python simulation of traffic flow.</sub>
    </td>
  </tr>
</table>

<!-- Tech stack -->
### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Fedora-51A2DA?style=for-the-badge&logo=fedora&logoColor=white" alt="Fedora">
  <img src="https://img.shields.io/badge/Linux-1e293b?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

<!-- Stats -->
### GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=matijalakner&show_icons=true&hide_border=true&bg_color=0f172a&title_color=f8fafc&icon_color=94a3b8&text_color=cbd5e1&include_all_commits=true&border_radius=8">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=matijalakner&show_icons=true&hide_border=true&bg_color=f8fafc&title_color=0f172a&icon_color=64748b&text_color=475569&include_all_commits=true&border_radius=8" alt="GitHub stats">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=matijalakner&layout=compact&hide_border=true&bg_color=0f172a&title_color=f8fafc&text_color=cbd5e1&langs_count=6&border_radius=8">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=matijalakner&layout=compact&hide_border=true&bg_color=f8fafc&title_color=0f172a&text_color=475569&langs_count=6&border_radius=8" alt="Top languages">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=matijalakner&bg_color=0f172a&color=cbd5e1&line=94a3b8&point=f8fafc&area=true&area_color=334155&hide_border=true&radius=8">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=matijalakner&bg_color=f8fafc&color=475569&line=64748b&point=0f172a&area=true&area_color=cbd5e1&hide_border=true&radius=8" alt="Contribution graph">
</picture>

</div>

<!-- Footer -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:334155,50:1e293b,100:0f172a&height=100&section=footer">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:94a3b8,50:cbd5e1,100:e2e8f0&height=100&section=footer" width="100%" alt="">
</picture>
