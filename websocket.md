A Javascript interface for FYERS API \{websocket\}.<br>
📦 [Node.js](https://www.npmjs.com/package/@extra-fyers/websocket),
🌐 [Web](https://www.npmjs.com/package/@extra-fyers/websocket.web),
📜 [Files](https://unpkg.com/@extra-fyers/websocket/),
📰 [Docs](https://nodef.github.io/extra-fyers/modules/websocket.html).

[FYERS] is one of the cheapest online stock brokers in India, that offers
trading in the equity (NSE, BSE), currency (NSE), and commodity segments (MCX).
The objective of this package is to provide a cleaner interface to FYERS API.
This `websocket` namespace provides the same interface as FYERS WebSocket API,
along with parsing of binary market data. This allows you to recieve *instant*
notifications of *order update* and *market data*.

Global functions such as `connectOrderUpdate()` are stateless and accept
`Authorization` as the first parameter. This authorization can be obtained be
performing login with `loginStep1()` and `loginStep2()` in the `http` interface.
On the other hand, global functions such as `subscribeOrderUpdate()` accept
`Connection` as the first parameter, which is returned by the connect functions.

This package is available in both *Node.js* and *Web* formats. The web format
is exposed as `extra_fyers_websocket` standalone variable and can be loaded from
[jsDelivr CDN].

> This is part of package [extra-fyers].<br>
> Stability: [Experimental](https://www.youtube.com/watch?v=L1j93RnIxEo).

[extra-fyers]: https://www.npmjs.com/package/extra-fyers
[jsDelivr CDN]: https://cdn.jsdelivr.net/npm/@extra-fyers/websocket.web/index.js

<br>

```javascript
const {http} = require('extra-fyers');

async function main() {
  var app_id       = '****';  // app_id recieved after creating app
  var access_token = '****';  // access_token recieved after login
  var auth = {app_id, access_token};

  // List equity and commodity fund limits.
  console.log(await http.getFunds(auth));

  // List holdings.
  console.log(await http.getHoldings(auth));

  // Place CNC market order for SBIN (equity) on NSE for 5 shares
  var id = await http.placeOrder(auth, {
    symbol: 'NSE:SBIN-EQ',
    productType: "CNC",
    qty: 5,
    side: 1, // BUY
    type: 2, // MARKET
    offlineOrder: "False"
  });

  // List postions for today (should list NSE:SBIN-EQ-CNC).
  console.log(await http.getPositions(auth));
}
main();
```

<br>
<br>


## Index

| Property | Description |
|  ----  |  ----  |
| [MARKET_DATA_URL] | Root URL for Market data notifications. |
| [ORDER_UPDATE_URL] | Root URL for Order update notifications. |
| [Connection] | Provides the API for creating and managing a WebSocket connection to a server, as well as for sending and receiving data on the connection. |
| [connectOrderUpdate] | Connect to Order update URL with WebSocket. |
| [subscribeOrderUpdate] | Subscribe to order update. |
| [unsubscribeOrderUpdate] | Unsubscribe to order update. |
| [connectMarketData] | Connect to Market data URL with WebSocket. |
| [subscribeMarketQuote] | Subscribe to market quote. |
| [subscribeMarketDepth] | Subscribe to market depth. |
| [unsubscribeMarketQuote] | Unsubscribe to market quote. |
| [unsubscribeMarketDepth] | Unsubscribe to market depth. |

<br>
<br>


## References

- [FYERS API Docs](https://myapi.fyers.in/docs/)
- [FYERS Community](https://community.fyers.in/)
- [The Kite Connect API Javascript client - v4](https://kite.trade/docs/kiteconnectjs/v3/index.html)
- [Intermarket Trading System (ITS)](https://www.investopedia.com/terms/i/intermarket-trading-system.asp)
- [What are stop loss orders and how to use them?](https://support.zerodha.com/category/trading-and-markets/margin-leverage-and-product-and-order-types/articles/what-are-stop-loss-orders-and-how-to-use-them)
- [How to use Stoploss-limit(SL) order like a Stoploss-Market(SLM) order?](https://support.zerodha.com/category/trading-and-markets/margin-leverage-and-product-and-order-types/articles/how-to-use-sl-l-order-like-a-sl-m-order)
- [What is disclosed quantity feature and how to use it?](https://support.zerodha.com/category/trading-and-markets/kite-web-and-mobile/articles/what-is-disclosed-quantity-feature-and-how-to-use-it)
- [What are cover orders and how to use them?](https://support.zerodha.com/category/trading-and-markets/product-and-order-types/order/articles/what-are-cover-orders-and-how-to-use-them)
- [What does CNC, MIS and NRML mean?](https://support.zerodha.com/category/trading-and-markets/margin-leverage-and-product-and-order-types/articles/what-does-cnc-mis-and-nrml-mean)

<br>
<br>

[![](https://img.youtube.com/vi/AGCC-_Cuhhw/maxresdefault.jpg)](https://www.youtube.com/watch?v=AGCC-_Cuhhw)

[MARKET_DATA_URL]: https://nodef.github.io/extra-fyers/modules/websocket.html#MARKET_DATA_URL
[ORDER_UPDATE_URL]: https://nodef.github.io/extra-fyers/modules/websocket.html#ORDER_UPDATE_URL
[Connection]: https://nodef.github.io/extra-fyers/modules/websocket.html#Connection
[connectOrderUpdate]: https://nodef.github.io/extra-fyers/modules/websocket.html#connectOrderUpdate
[subscribeOrderUpdate]: https://nodef.github.io/extra-fyers/modules/websocket.html#subscribeOrderUpdate
[unsubscribeOrderUpdate]: https://nodef.github.io/extra-fyers/modules/websocket.html#unsubscribeOrderUpdate
[connectMarketData]: https://nodef.github.io/extra-fyers/modules/websocket.html#connectMarketData
[subscribeMarketQuote]: https://nodef.github.io/extra-fyers/modules/websocket.html#subscribeMarketQuote
[subscribeMarketDepth]: https://nodef.github.io/extra-fyers/modules/websocket.html#subscribeMarketDepth
[unsubscribeMarketQuote]: https://nodef.github.io/extra-fyers/modules/websocket.html#unsubscribeMarketQuote
[unsubscribeMarketDepth]: https://nodef.github.io/extra-fyers/modules/websocket.html#unsubscribeMarketDepth
