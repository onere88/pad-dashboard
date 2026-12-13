# Pad Dashboard

A light, widget-style dashboard for an old tablet standing in landscape on a desk. One HTML file, no build step, no API keys.

- Big clock and date
- Current weather with today's high and low
- Two reference quotes (data delay or availability varies by market) and KRW exchange rates (USD, 100 JPY)
- Three to-dos for today, saved in the browser
- A D-day countdown

Built to run all day on a modest Android tablet in Chrome: no heavy animation, data refreshes quietly in the background (weather every 15 minutes, exchange-rate checks every hour against a daily source).

## Use it

Serve `index.html` over HTTP locally, or use GitHub Pages (`main`, `/(root)`) and open the published HTTPS link on the tablet. Tap **전체 화면** (full screen) to hide the browser bar.

## Make it yours

Edit the `CONFIG` block at the top of the script in `index.html`:

```js
const CONFIG={
  timeZone:'Asia/Seoul',
  city:{name:'서울',lat:37.5665,lon:126.978},
  stocks:[
    {name:'현대차',symbol:'KRX:005380'},
    {name:'QLD',symbol:'AMEX:QLD'}
  ],
  countdown:{name:'새해',start:'2027-01-01',end:'2027-01-01'}
};
```

- `city`: name shown on the card, plus latitude and longitude for the weather.
- `stocks`: TradingView symbols, written as `EXCHANGE:TICKER`.
- `countdown`: a name and a start date. Give an `end` date for a trip and the card counts the days while it lasts.

## Data sources

- Weather: [Open-Meteo](https://open-meteo.com/) (free for non-commercial use, data under CC BY 4.0)
- Exchange rates: [ExchangeRate-API](https://www.exchangerate-api.com) open access endpoint, updated once a day, with [Frankfurter](https://frankfurter.dev/) as a fallback
- Stock quotes: TradingView Single Ticker widgets, with direct symbol links when embedding is unavailable. Market quotes are reference only; there is no brokerage connection.
- Font: [Pretendard](https://github.com/orioncactus/pretendard)

---

## 한국어 요약

책상 위에 가로로 세워 둔 오래된 태블릿에 띄워 두는 밝은 위젯형 대시보드예요. HTML 파일 하나로 돌아가고, API 키가 필요 없어요.

- 큰 시계와 날짜, 현재 날씨(최고·최저 기온)
- 주식 2개(참고 시세, 지연·제공 여부는 시장별로 다름), 원/달러·원/100엔 환율
- 오늘 할 일 3개(브라우저에 저장)와 D-day

`index.html` 맨 위의 `CONFIG`에서 도시, 주식 종목, D-day 날짜를 바꿀 수 있어요.

할 일은 브라우저에만 저장되고 기기 간에 동기화되지 않아요. 공개 데모의 날씨 기본값은 서울이며 실제 기기 위치를 요청하지 않아요.
