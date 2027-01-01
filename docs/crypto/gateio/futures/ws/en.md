---
exchange: gateio
source_url: https://www.gate.com/docs/developers/futures/ws/en
api_type: WebSocket
updated_at: 2027-01-01 19:01:03.686726
---

# Gate Futures WebSocket v4.0.0

* Python 
  * Golang 
  * python µs 
  * golang µs 

v4.0.0 · Stable


Gate provides a simple and robust WebSocket API to integrate trading data from Gate's BTC-, USDT-, and USD1-settled futures contracts into your business or application.

We have language bindings in `Python` and `Golang` , more in the future! You can view code examples in the dark area to the right, and you can switch the programming language of the examples with the tabs in the top right.

##  Server URL

We provide BTC-, USDT-, and USD1-settled futures contract trade server URLs. You can choose one according to your condition.

###  BTC Contract

Base URLs:

  * Real Trading: `wss://fx-ws.gateio.ws/v4/ws/btc`
  * TestNet Trading: `wss://fx-ws-testnet.gateio.ws/v4/ws/btc`

###  USDT Contract

Base URLs:

  * Real Trading: `wss://fx-ws.gateio.ws/v4/ws/usdt`
  * Real Trading SBE: `wss://fx-ws.gateio.ws/v4/ws/usdt/sbe`
  * TestNet: `wss://ws-testnet.gate.com/v4/ws/futures/usdt`

###  USD1 Contract

Base URLs:

  * Real Trading: `wss://fx-ws.gateio.ws/v4/ws/usd1`
  * Contract example: `BTC_USD1`

TIP

We recommend using SBE for faster market data and lower bandwidth usage.

WARNING

If you use old server urls(`wss://fx-ws.gateio.ws/v4/ws` or `wss://fx-ws-testnet.gateio.ws/v4/ws`), we will use BTC contract for you.

##  Changelog

2026-12-29

  * Added subscription and update examples for the public Rpi Best ask/bid channel (`futures.rpi_bbo`).

2026-12-04

  * `rpi_taker_access` on `futures.order_place` uses the same rules for 1.0 users and 3.0 users. See RPI liquidity access (Speed Bump).
  * JSON pushes on `futures.balances` add `contract`, the contract market for that balance change. The field is omitted when there is no contract market, or when the value is empty or `-`. PB and SBE do not include this field.
  * TestNet SBE for `futures.orders` adds `updateId64`. This is a compatible extension, not a breaking change: a schema version 1 decoder can still decode the same order frame. Production stays on schema version 1 and does not include this field. See TestNet updateId64 for futures.orders.

2026-11-26

  * The request header `timeUnit: microsecond` adds microsecond fields. The URL query `timeUnit=microsecond` does the same. Public channels apply to every such connection. Private channels apply only to OMS 3.0 users. See Microsecond timestamps.

2026-11-20

  * RPI (Retail Price Improvement) liquidity access is open to API users. A single order can set `rpi_taker_access`. See RPI liquidity access (Speed Bump).

2026-11-19

  * 3.0 users can pass `X-Gate-Client-Send-Us` and `X-Gate-Timeout-Window-Us` in `payload.req_header` on `futures.order_place`, `futures.order_cancel`, `futures.order_amend`, and `futures.order_cancel_cp`. These two parameters take effect in the matching engine. The matching engine rejects the request when the elapsed time since the client send timestamp exceeds the timeout window. `futures.order_batch_place`, `futures.order_cancel_ids`, `futures.order_list`, and `futures.order_status` do not forward these fields. See Request timeout for 3.0 users.

2026-10-22

  * Clarified the purpose of `futures.adl_warning`, the meanings of its three market-level risk states, and their relationship to individual positions and actual ADL events.

2026-10-16

  * Added `futures.orders_v2` for live trading and TestNet, available only to UTA3.0 users of the USDT-settled futures API WebSocket. The JSON channel pushes order creation, fill, amendment, and cancellation updates with Order Management System (OMS) and Matching Engine (ME) millisecond timestamps, without clearing information.

2026-10-14

  * Added public channels `futures.rpi_order_book` and `futures.rpi_obu` to push RPI full order book snapshots

2026-08-25

  * Added the public `futures.adl_warning` channel for market-level ADL risk warnings

2026-08-20

  * Added channel `futures.contract_info` to push contract precision information (quanto multiplier, order price precision, mark price precision) and risk limit tier changes
  * Channel `futures.public_liquidates` is changed to aggregated push: multiple liquidate orders of the same contract within one aggregation period are merged into an array and pushed in a batch, instead of dropping other liquidate orders within the period

2026-08-19

  * Added USD1-settled futures WebSocket support at `wss://fx-ws.gateio.ws/v4/ws/usd1`; use the lowercase `usd1` value for `settle`

2026-04-14

  * Channels support SBE data push: `futures.trades`, `futures.obu`, `futures.book_ticker`, `futures.tickers`, `futures.candlesticks`, `futures.order_book`, `futures.order_book_update`, `futures.usertrades`, `futures.positions`, `futures.orders`.
  * For usage details, see the SBE Data Push section.

2026-03-30

  * `futures.order_place` request payload: corrected `iceberg` to type `string` (was documented as `int64`) and optional (was documented as required)

2026-02-09

  * Testnet environment: some channels now support SBE data push
  * Main environment rollout will be synced separately

2026-02-04

  * `futures.obu` testnet environment added immediate first snapshot push. This snapshot is pushed before the subscription request response, which differs from the previous behavior where the snapshot was pushed after the response. Please note this behavior change.
  * Main environment rollout will be synced separately

2026-01-07

  * Added field `market_order_slip_ratio` to `futures.orders` (preset slippage ratio for market orders)
  * `futures.order_place` `futures.order_batch_place` added field `market_order_slip_ratio` (allows maximum slippage for custom market orders)

2025-12-09

  * The number of contracts supports decimals, and all pushed contracts, trading volume, etc. are changed to strings (possibly decimals).

  * How to connect to websocket decimal support:

  * When requesting a link to a websocket again, add the header of `"X-Gate-Size-Decimal": "1"`, and the number of shares, trading volume, etc. will be a string (possibly a decimal).

    * If you do not add the header of `"X-Gate-Size-Decimal": "1"` when linking to a websocket, the push will keep the original field type (int).
    * `Please switch to string push support as soon as possible, and the subsequent shaping push will be offline (the offline time will be notified separately).`
    * If there is a decimal size, if the user is still using the int push, then the pushed size will be rounded down, for example, the size of `1.1`, `1.5`, and `1.7` will be `1`.
  * The following push channels and corresponding fields will be affected.

channel | field  
---|---  
futures.trades | size  
futures.tickers | total_size  
futures.book_ticker | A B  
futures.order_book_update | a.s、b.s  
futures.order_book | a.s、b.s  
futures.obu | size  
futures.candlesticks | v  
futures.liquidates | left、size、 order_size  
futures.public_liquidates | size  
futures.contract_stats | long_liq_size、short_liq_size、open_interest  
futures.orders | iceberg、left、size  
futures.usertrades | size  
futures.auto_deleverages | position_size、trade_size  
futures.positions | size  
futures.autoorders | position_size、 trade_size  
  
  * The following API request channels will be affected, mainly involving fields such as the number of contracts and trading volume.

channel | field  
---|---  
futures.order_place | size、left  
futures.order_batch_place | size  
futures.order_cancel | size、left  
futures.order_cancel_cp | size、left  
futures.order_amend | size、left  
futures.order_list | size、left  
futures.order_status | size、left  
  
2025-09-25

  * Add `Positions ADL API` documentation

2025-05-22

  * Added documentation for the Order Book V2 API
  * Added a new field `full` to `futures.order_book_update`

2025-04-25

  * Futures Account Trade has added a new `futures.order_cancel_ids` channel.
  * `futures.order_book` and `futures.order_book_update` have added a new depth level field `l`.

2025-04-18

  * Add additional code examples to the documentation.

2025-03-24

  * Fixed the incorrect descriptions in some documents of the order_book channel.
  * Fixed the incorrect descriptions in some documents of the orders channel.

2025-03-21

  * The documentation for channel `futures.orders` has been updated, with new explanations added for fields such as `update_id`, `update_time`, `biz_info`, `stop_profit_price`, `stop_loss_price`.

2025-03-12

  * Add new field `contract` in channel `contract_stats`
  * Updated the Futures Account Trade module and added the `x-gate-exptime` field
  * Fixed some descriptive errors in the Futures Account Trade documentation

2025-02-19

  * Added channel `futures.public_liquidates` to push liquidate orders snapshot

2025-02-10

  * Updated the Futures Account Trade module and added `x_in_time`, `x_out_time`, `conn_trace_id`, `trace_id` fields
  * `futures.order_place`, `futures.order_batch_place`, `futures.order_cancel`, `futures.order_cancel_cp` and `futures.order_amend` added `x_gate_ratelimit_requests_remain`, `x_gate_ratelimit_limit` and `x_gat_ratelimit_reset_timestamp` fields

2024-11-18

  * remove `10` level and `1000ms` interval in channel `futures.order_book_update`

2023-09-21

  * Add new field `is_internal` in channel `futures.trades`

2023-08-18

  * Add WebSocket API
  * WebSocket API allows placing, canceling, amending, querying orders through a WebSocket connection.

2023-07-07

  * Add new interval `20ms` in channel `futures.order_book_update`, please note that the interval of `20ms` is only supported for `20` levels.

2023-06-20

  * Add `update_id` of `futures.positions`

2022-12-22

  * Add new field `auto_size` in `futures.autoorders` initial struct, field detail to http api

2022-11-22

  * Add new field `time_ms` in common msg response for time of message created

2022-08-11

  * Add new field `text` in user trades notification
  * Add new fields `low_24h` and `high_24h` in tickers notification

2022-04-15

  * Add new field `currency` in balance notification

2021-03-31

  * Add milliseconds field `t` in `futures.book_ticker` and `futures.order_book` response

2021-03-10

  * Add new order book channel `futures.book_ticker` to push best ask/bid in realtime
  * Add new order book channel `futures.order_book_update` to push order book change with user specified update frequency
  * Add local order book maintenance documentation

2021-03-01

  * Add new millisecond-precision timestamp ended with `_ms` in server notification.
  * Add new field `id` in order book `all` notification.

2020-8-08

  * Add a complete code demo(golang, python)

2020-8-07

  * Add auto orders subscription

2020-7-07

  * Add order book annotation

2020-4-30

  * Add positions subscription

2019-11-06

  * Add USDT futures contract
  * Add volume_24h_base field, volume_24h_settle field, volume_24h_quote field for tickers
  * Remove old server urls(`wss://fx-ws.gateio.ws/v4/ws` or `wss://fx-ws-testnet.gateio.ws/v4/ws`)

TIP

If you use old server urls(`wss://fx-ws.gateio.ws/v4/ws` or `wss://fx-ws-testnet.gateio.ws/v4/ws`), we will use BTC contract for you.

2019-10-22

  * Add application layer ping/pong message

2019-04-30

  * Add index and mark candlestick subscription
  * Add funding_rate_indicative field for tickers
  * Add is_reduce_only and status field for orders

2019-02-13

  * Change WebSocket base url
  * Add volume_24h_usd field and volume_24h_btc field for tickers

2019-01-11

  * Add position_closes and balances subscription
  * Del finish_time field for auto_deleverages and liquidates
  * Add time field for auto_deleverages and liquidates

Demo WebSocket application
    
    
    # !/usr/bin/env python
    # coding: utf-8
    
    import hashlib
    import hmac
    import json
    import logging
    import time
    import threading
    
    from websocket import WebSocketApp
    
    logging.basicConfig(level=logging.INFO)
    logger = logging.getLogger(__name__)
    
    event = threading.Event()
    
    class GateWebSocketApp(WebSocketApp):
    
      def __init__(self, url, api_key, api_secret, **kwargs):
        super(GateWebSocketApp, self).__init__(url, **kwargs)
        self._api_key = api_key
        self._api_secret = api_secret
    
      def _send_ping(self):
        while not event.wait(10):
          self.last_ping_tm = time.time()
          if self.sock:
            try:
              self.sock.ping()
            except Exception as ex:
              logger.warning("send_ping routine terminated: {}".format(ex))
              break
            try:
              self._request("futures.ping", auth_required=False)
            except Exception as e:
              raise e
    
      def _request(self, channel, event=None, payload=None, auth_required=True):
        current_time = int(time.time())
        data = {
          "time": current_time,
          "channel": channel,
          "event": event,
          "payload": payload,
        }
        if auth_required:
          message = 'channel=%s&event=%s&time=%d' % (channel, event, current_time)
          data['auth'] = {
            "method": "api_key",
            "KEY": self._api_key,
            "SIGN": self.get_sign(message),
          }
        data = json.dumps(data)
        logger.info('request: %s', data)
        self.send(data)
    
      def get_sign(self, message):
        h = hmac.new(self._api_secret.encode("utf8"), message.encode("utf8"), hashlib.sha512)
        return h.hexdigest()
    
      def subscribe(self, channel, payload=None, auth_required=True):
        self._request(channel, "subscribe", payload, auth_required)
    
      def unsubscribe(self, channel, payload=None, auth_required=True):
        self._request(channel, "unsubscribe", payload, auth_required)
    
    
    def on_message(ws, message):
      # type: (GateWebSocketApp, str) -> None
      # handle message received
      logger.info("message received from server: {}".format(message))
    
    
    def on_open(ws):
      # type: (GateWebSocketApp) -> None
      # subscribe to channels interested
      logger.info('websocket connected')
      ws.subscribe("futures.tickers", ['BTC_USDT'], False)
    
    # custom header
    custom_headers = {
      "X-Gate-Size-Decimal": "1"
    }
    
    if __name__ == "__main__":
      logging.basicConfig(format="%(asctime)s - %(message)s", level=logging.DEBUG)
      app = GateWebSocketApp("wss://fx-ws.gateio.ws/v4/ws/usdt",
                             "YOUR_API_KEY",
                             "YOUR_API_SECRET",
                             on_open=on_open,
                             on_message=on_message,
                             header=custom_headers)
      app.run_forever(ping_interval=5)
    

Demo WebSocket application
    
    
    # !/usr/bin/env python
    # coding: utf-8
    
    import hashlib
    import hmac
    import json
    import logging
    import time
    import threading
    
    from websocket import WebSocketApp
    
    logging.basicConfig(level=logging.INFO)
    logger = logging.getLogger(__name__)
    
    event = threading.Event()
    
    class GateWebSocketApp(WebSocketApp):
    
      def __init__(self, url, api_key, api_secret, **kwargs):
        super(GateWebSocketApp, self).__init__(url, **kwargs)
        self._api_key = api_key
        self._api_secret = api_secret
    
      def _send_ping(self):
        while not event.wait(10):
          self.last_ping_tm = time.time()
          if self.sock:
            try:
              self.sock.ping()
            except Exception as ex:
              logger.warning("send_ping routine terminated: {}".format(ex))
              break
            try:
              self._request("futures.ping", auth_required=False)
            except Exception as e:
              raise e
    
      def _request(self, channel, event=None, payload=None, auth_required=True):
        current_time = int(time.time())
        data = {
          "time": current_time,
          "channel": channel,
          "event": event,
          "payload": payload,
        }
        if auth_required:
          message = 'channel=%s&event=%s&time=%d' % (channel, event, current_time)
          data['auth'] = {
            "method": "api_key",
            "KEY": self._api_key,
            "SIGN": self.get_sign(message),
          }
        data = json.dumps(data)
        logger.info('request: %s', data)
        self.send(data)
    
      def get_sign(self, message):
        h = hmac.new(self._api_secret.encode("utf8"), message.encode("utf8"), hashlib.sha512)
        return h.hexdigest()
    
      def subscribe(self, channel, payload=None, auth_required=True):
        self._request(channel, "subscribe", payload, auth_required)
    
      def unsubscribe(self, channel, payload=None, auth_required=True):
        self._request(channel, "unsubscribe", payload, auth_required)
    
    
    def on_message(ws, message):
      # type: (GateWebSocketApp, str) -> None
      # handle message received
      logger.info("message received from server: {}".format(message))
    
    
    def on_open(ws):
      # type: (GateWebSocketApp) -> None
      # subscribe to channels interested
      logger.info('websocket connected')
      ws.subscribe("futures.tickers", ['BTC_USDT'], False)
    
    # custom header
    custom_headers = {
      "X-Gate-Size-Decimal": "1",
        "timeUnit": "microsecond"
    }
    
    if __name__ == "__main__":
      logging.basicConfig(format="%(asctime)s - %(message)s", level=logging.DEBUG)
      app = GateWebSocketApp("wss://fx-ws.gateio.ws/v4/ws/usdt",
                             "YOUR_API_KEY",
                             "YOUR_API_SECRET",
                             on_open=on_open,
                             on_message=on_message,
                             header=custom_headers)
      app.run_forever(ping_interval=5)
    

Demo WebSocket application
    
    
    package main
    
    import (
    	"crypto/hmac"
    	"crypto/sha512"
    	"crypto/tls"
    	"encoding/hex"
    	"encoding/json"
    	"fmt"
    	"io"
    	"net/url"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    type Msg struct {
    	Time    int64    `json:"time"`
    	Channel string   `json:"channel"`
    	Event   string   `json:"event"`
    	Payload []string `json:"payload"`
    	Auth    *Auth    `json:"auth"`
    }
    
    type Auth struct {
    	Method string `json:"method"`
    	KEY    string `json:"KEY"`
    	SIGN   string `json:"SIGN"`
    }
    
    const (
    	Key    = "YOUR_API_KEY"
    	Secret = "YOUR_API_SECRETY"
    )
    
    func sign(channel, event string, t int64) string {
    	message := fmt.Sprintf("channel=%s&event=%s&time=%d", channel, event, t)
    	h2 := hmac.New(sha512.New, []byte(Secret))
    	io.WriteString(h2, message)
    	return hex.EncodeToString(h2.Sum(nil))
    }
    
    func (msg *Msg) sign() {
    	signStr := sign(msg.Channel, msg.Event, msg.Time)
    	msg.Auth = &Auth{
    		Method: "api_key",
    		KEY:    Key,
    		SIGN:   signStr,
    	}
    }
    
    func (msg *Msg) send(c *websocket.Conn) error {
    	msgByte, err := json.Marshal(msg)
    	if err != nil {
    		return err
    	}
    	return c.WriteMessage(websocket.TextMessage, msgByte)
    }
    
    func NewMsg(channel, event string, t int64, payload []string) *Msg {
    	return &Msg{
    		Time:    t,
    		Channel: channel,
    		Event:   event,
    		Payload: payload,
    	}
    }
    
    func main() {
    	u := url.URL{Scheme: "wss", Host: "fx-ws.gateio.ws", Path: "/v4/ws/usdt"}
    	websocket.DefaultDialer.TLSClientConfig = &tls.Config{RootCAs: nil, InsecureSkipVerify: true}
    	c, _, err := websocket.DefaultDialer.Dial(u.String(),  http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		panic(err)
    	}
    	c.SetPingHandler(nil)
    
    	// read msg
    	go func() {
    		for {
    			_, message, err := c.ReadMessage()
    			if err != nil {
    				c.Close()
    				panic(err)
    			}
    			fmt.Printf("recv: %s\n", message)
    		}
    	}()
    
    	t := time.Now().Unix()
    	pingMsg := NewMsg("futures.ping", "", t, []string{})
    	err = pingMsg.send(c)
    	if err != nil {
    		panic(err)
    	}
    
    	// subscribe order book
    	orderBookMsg := NewMsg("futures.order_book", "subscribe", t, []string{"BTC_USDT"})
    	err = orderBookMsg.send(c)
    	if err != nil {
    		panic(err)
    	}
    
    	// subscribe positions
    	positionsMsg := NewMsg("futures.positions", "subscribe", t, []string{"USERID", "BTC_USDT"})
    	positionsMsg.sign()
    	err = positionsMsg.send(c)
    	if err != nil {
    		panic(err)
    	}
    
    	select {}
    }
    

Demo WebSocket application
    
    
    package main
    
    import (
    	"crypto/hmac"
    	"crypto/sha512"
    	"crypto/tls"
    	"encoding/hex"
    	"encoding/json"
    	"fmt"
    	"io"
    	"net/url"
    	"time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    type Msg struct {
    	Time    int64    `json:"time"`
    	Channel string   `json:"channel"`
    	Event   string   `json:"event"`
    	Payload []string `json:"payload"`
    	Auth    *Auth    `json:"auth"`
    }
    
    type Auth struct {
    	Method string `json:"method"`
    	KEY    string `json:"KEY"`
    	SIGN   string `json:"SIGN"`
    }
    
    const (
    	Key    = "YOUR_API_KEY"
    	Secret = "YOUR_API_SECRETY"
    )
    
    func sign(channel, event string, t int64) string {
    	message := fmt.Sprintf("channel=%s&event=%s&time=%d", channel, event, t)
    	h2 := hmac.New(sha512.New, []byte(Secret))
    	io.WriteString(h2, message)
    	return hex.EncodeToString(h2.Sum(nil))
    }
    
    func (msg *Msg) sign() {
    	signStr := sign(msg.Channel, msg.Event, msg.Time)
    	msg.Auth = &Auth{
    		Method: "api_key",
    		KEY:    Key,
    		SIGN:   signStr,
    	}
    }
    
    func (msg *Msg) send(c *websocket.Conn) error {
    	msgByte, err := json.Marshal(msg)
    	if err != nil {
    		return err
    	}
    	return c.WriteMessage(websocket.TextMessage, msgByte)
    }
    
    func NewMsg(channel, event string, t int64, payload []string) *Msg {
    	return &Msg{
    		Time:    t,
    		Channel: channel,
    		Event:   event,
    		Payload: payload,
    	}
    }
    
    func main() {
    	u := url.URL{Scheme: "wss", Host: "fx-ws.gateio.ws", Path: "/v4/ws/usdt"}
    	websocket.DefaultDialer.TLSClientConfig = &tls.Config{RootCAs: nil, InsecureSkipVerify: true}
    	c, _, err := websocket.DefaultDialer.Dial(u.String(),  http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		panic(err)
    	}
    	c.SetPingHandler(nil)
    
    	// read msg
    	go func() {
    		for {
    			_, message, err := c.ReadMessage()
    			if err != nil {
    				c.Close()
    				panic(err)
    			}
    			fmt.Printf("recv: %s\n", message)
    		}
    	}()
    
    	t := time.Now().Unix()
    	pingMsg := NewMsg("futures.ping", "", t, []string{})
    	err = pingMsg.send(c)
    	if err != nil {
    		panic(err)
    	}
    
    	// subscribe order book
    	orderBookMsg := NewMsg("futures.order_book", "subscribe", t, []string{"BTC_USDT"})
    	err = orderBookMsg.send(c)
    	if err != nil {
    		panic(err)
    	}
    
    	// subscribe positions
    	positionsMsg := NewMsg("futures.positions", "subscribe", t, []string{"USERID", "BTC_USDT"})
    	positionsMsg.sign()
    	err = positionsMsg.send(c)
    	if err != nil {
    		panic(err)
    	}
    
    	select {}
    }
    

##  API Overview

###  Method

Each general api (such as ticker, order book etc.) supports some different event messages, they are:

  1. **`subscribe`** (**RECOMMENDED TO USE**)

Subscribe to receive notification from server when new data is available.

  2. **`unsubscribe`**

Server will not send new data notification if unsubscribed.

  3. **`update`**

If new subscribed data(incremental data) is available, server will send a notification to client.

  4. **`all`**

If new subscribed data(all data) is available, server will send a notification to client.

###  Request

Each request follows a common format, which contains `time`, `channel`, `event` and `payload`.

Requestparameter | type | required | description  
---|---|---|---  
`id` | Integer | No | Optional request id which will be sent back by the server to help you identify which request the server responds to  
`time` | Integer | Yes | Request time  
`channel` | String | Yes | Request subscribe/unsubscribe channel  
`auth` | String | No | Request auth info, see Authentication section for details  
`event` | String | Yes | Request event (subscribe/unsubscribe/update/all/api)  
`payload` | Array | Yes | Request detail parameters  
  
###  Response

Similar with request, response follows a common format composed of `time`, `channel`, `event` , `error` and `result`.

Responsefield | type | required | description  
---|---|---|---  
`time` | Integer | Yes | Response time  
`time_ms` | Integer | Yes | Response time of millisecond  
`time_us` | Integer | No | Same as the `time` field, microsecond precision  
`channel` | String | Yes | Response channel  
`event` | String | Yes | Response channel event (update/all)  
`error` | Object | Yes | Response error  
`result` | Any | Yes | New data notification from the server, or response to client requests. Null if`error` is not null.  
  
Note: type of `result` is channel specific if it's server-initiated data update notification, but response to client subscription request always set the `result` to `{"status": "success"}`. To verify if subscription request is successful or not, you only need to check if `error` field is null. Parsing `result` field is not necessary.

###  Microsecond timestamps

Enable this at handshake with either of the following. It cannot be changed after the connection is established:

  * Header: `timeUnit: microsecond`
  * URL query: `timeUnit=microsecond`

The value must be lowercase `microsecond`. `Microsecond`, an empty string, and a value with spaces leave the connection unchanged. The header name is case-insensitive. The query name is case-sensitive and must be `timeUnit`. Either one enables the connection. A connection without this parameter stays the same as before this release.

Existing second and millisecond fields stay. Only microsecond fields are added, and they are integers. SBE does not add these fields. PB uses the same switch as JSON. A PB frame on a connection that did not enable this stays the same as before.

Subscribe acknowledgements, errors, and `futures.pong` add only the outer `time_us`. Business microseconds are not added inside `result`. `time_us` is the Unix time in microseconds when the server sends that message.

URL example: `wss://fx-ws.gateio.ws/v4/ws/usdt?timeUnit=microsecond`

####  Public channels

Every enabled connection receives these fields, whether or not the user is OMS 3.0.

Public channelsChannel | Kept | Added  
---|---|---  
`futures.trades` | `create_time`, `create_time_ms` | `create_time_us`  
`futures.order_book`, `futures.order_book_update`, `futures.obu`, `futures.rpi_order_book`, `futures.rpi_obu`, `futures.book_ticker`, `futures.rpi_bbo` | `t` (milliseconds) | `t_us`  
`futures.tickers` | `t` (milliseconds) | `t_us`  
`futures.candlesticks` | `t` (seconds) | `t_us`  
`futures.public_liquidates` | `time`, `time_ms` | `time_us`  
`futures.contract_stats` | `time` (seconds) | `time_us`  
  
Microsecond examples are in each channel's notification section.

####  Private channels for OMS 3.0

Fields are added only when the connection is enabled and the message is handled for an OMS 3.0 user. Private updates for other users stay the same as a connection that did not enable this: no outer `time_us` and no business microsecond fields.

Private channels for OMS 3.0Channel | Kept | Added  
---|---|---  
`futures.orders`, `futures.orders_v2` | `create_time`, `create_time_ms`, `update_time`, `update_time_ms`, `finish_time`, `finish_time_ms` | `create_time_us`, `update_time_us`, `finish_time_us`  
`futures.usertrades` | `create_time`, `create_time_ms` | `create_time_us`  
`futures.balances`, `futures.positions`, `futures.liquidates`, `futures.reduce_risk_limits`, `futures.auto_deleverages` | `time`, `time_ms` | `time_us`  
  
Microsecond examples are in each channel's notification section.

When the connection is enabled and the user is OMS 3.0, order placement, cancellation, amendment, and order query responses also add the corresponding microsecond fields. `header` adds `time_us` and `response_time_us`. The order object adds `create_time_us`, `update_time_us`, and `finish_time_us`. `futures.login` does not. Examples are in each operation's response section.

Channel specific description below will only give the server-initiated data update notification format for simplicity.

###  Error

In case of error, you receive a message containing the proper error code and message within an error object.

ErrorCode | Message  
---|---  
`1` | `invalid argument struct`  
`2` | `invalid argument`  
`3` | `service error`  
`4` | `authentication fail`  
  
##  Authentication

Request body needs to carry authentication information if channels are private, e.g. `futures.usertrades`

WebSocket authentication uses the same signature calculation method with HTTP API, but has the following differences:

  1. Signature string concatenation method: `channel=<channel>&event=<event>&time=<time>`, where `<channel>`, `<event>`, `<time>` are corresponding request information
  2. Authentication information are sent in request body in field `auth`.

You can log into the console to retrieve futures API key and secret.

field | type | description  
---|---|---  
`method` | String | Allowed value:`api_key`  
`KEY` | String | User key string  
`SIGN` | String | User sign string  
  
Code example
    
    
    span
    

Code example
    
    
    span
    

Code example
    
    
    package main
    
    import (
    	"crypto/hmac"
    	"crypto/sha512"
    	"encoding/hex"
    	"encoding/json"
    	"fmt"
    	"time"
    )
    
    func genSign(channel, event string, timestamp int64) map[string]string {
    	apiKey := "YOUR_API_KEY"
    	apiSecret := "YOUR_API_SECRET"
    
    	s := fmt.Sprintf("channel=%s&event=%s&time=%d", channel, event, timestamp)
    	h := hmac.New(sha512.New, []byte(apiSecret))
    	h.Write([]byte(s))
    	sign := hex.EncodeToString(h.Sum(nil))
    
    	return map[string]string{
    		"method": "api_key",
    		"KEY":    apiKey,
    		"SIGN":   sign,
    	}
    }
    
    func main() {
    	timestamp := time.Now().Unix()
    	request := map[string]interface{}{
    		"id":      time.Now().UnixNano() / 1e3,
    		"time":    timestamp,
    		"channel": "futures.orders",
    		"event":   "subscribe",
    		"payload": []string{"20011", "BTC_USDT"},
    	}
    	request["auth"] = genSign(request["channel"].(string), request["event"].(string), timestamp)
    
    	jsonBytes, _ := json.Marshal(request)
    	fmt.Println(string(jsonBytes))
    }
    

Code example
    
    
    package main
    
    import (
    	"crypto/hmac"
    	"crypto/sha512"
    	"encoding/hex"
    	"encoding/json"
    	"fmt"
    	"time"
    )
    
    func genSign(channel, event string, timestamp int64) map[string]string {
    	apiKey := "YOUR_API_KEY"
    	apiSecret := "YOUR_API_SECRET"
    
    	s := fmt.Sprintf("channel=%s&event=%s&time=%d", channel, event, timestamp)
    	h := hmac.New(sha512.New, []byte(apiSecret))
    	h.Write([]byte(s))
    	sign := hex.EncodeToString(h.Sum(nil))
    
    	return map[string]string{
    		"method": "api_key",
    		"KEY":    apiKey,
    		"SIGN":   sign,
    	}
    }
    
    func main() {
    	timestamp := time.Now().Unix()
    	request := map[string]interface{}{
    		"id":      time.Now().UnixNano() / 1e3,
    		"time":    timestamp,
    		"channel": "futures.orders",
    		"event":   "subscribe",
    		"payload": []string{"20011", "BTC_USDT"},
    	}
    	request["auth"] = genSign(request["channel"].(string), request["event"].(string), timestamp)
    
    	jsonBytes, _ := json.Marshal(request)
    	fmt.Println(string(jsonBytes))
    }
    

#  SBE Data Push

##  Integrating with SBE

  * Endpoint: append `/sbe` to the existing WebSocket URL: 
    * prod: `wss://fx-ws.gateio.ws/v4/ws/usdt/sbe`
    * testnet: `wss://ws-testnet.gate.com/v4/ws/futures/usdt/sbe`
  * Schema URLs: 
    * `prod`: [gate_fex_ws_prod_latest.xml ](https://github.com/gate/gatews/blob/master/sbe/schemas/prod/gate_fex_ws_latest.xml)
    * `testnet`: [gate_fex_ws_testnet_latest.xml ](https://github.com/gate/gatews/blob/master/sbe/schemas/testnet/gate_fex_ws_testnet_latest.xml)
  * To specify `sbe_schema_id`, pass it as a query parameter, e.g. `wss://ws-testnet.gate.com/v4/ws/futures/usdt/sbe?sbe_schema_id=1`
    * Supported `sbe_schema_id` values are `0` and `1`; for client-side testing of SBE schema incompatible-upgrade behavior
    * If `sbe_schema_id` is omitted, the latest schema version is used by default
    * An invalid `sbe_schema_id` will trigger a system notification after connection and be adjusted to the latest schema version
    * An outdated `sbe_schema_id` will trigger a system notification after connection reminding you to upgrade to the latest SBE schema; the connection will still use the client-specified old schema version

###  TestNet updateId64 for futures.orders

TestNet `futures.orders` uses [gate_fex_ws_testnet_latest.xml ](https://github.com/gate/gatews/blob/master/sbe/schemas/testnet/gate_fex_ws_testnet_latest.xml). That schema is version 2, `semanticVersion` `1.1.0`, and appends `updateId64` at the end of the result group. This is a compatible extension, not a breaking change. A schema version 1 decoder can still decode the same order frame. Production [gate_fex_ws_latest.xml ](https://github.com/gate/gatews/blob/master/sbe/schemas/prod/gate_fex_ws_latest.xml) stays on schema version 1 and does not include this field.

  * The schema id remains 1 and `templateId` remains 10. Only order frames set message header `version` to 2. Other channels stay on version 1.
  * `updateId64` is field 31, type int64, `sinceVersion` 2, placed after `user`. It carries the full `update_id`.
  * The original `updateId` (field 10, int8) stays. Values outside -128 to 127 are still clamped to that range.
  * A schema version 1 decoder skips these 8 bytes on an order frame whose `version` is 2, and the following strings stay aligned.
  * JSON and PB `update_id` are unchanged and remain the full integer.

System notification for invalid sbe_schema_id
    
    
    {
      "time": 1770600979,
      "time_ms": 1770600979609,
      "channel": "futures.system",
      "event": "update",
      "result": {
        "type": "invalid_sbe_schema_id",
        "msg": "Your sbe_schema_id '011' does not exist, it has been adjusted to the default sbe_schema_id '1'."
      }
    }
    

System notification for outdated sbe_schema_id
    
    
    {
      "time": 1770601096,
      "time_ms": 1770601096665,
      "channel": "futures.system",
      "event": "update",
      "result": {
        "type": "outdated_sbe_schema_id",
        "msg": "Your sbe_schema_id '0' is outdated, please upgrade to the latest version '1'."
      }
    }
    

##  SBE Usage

  * Use `JSON` for requests and first responses; use `SBE` for data push.
  * The same connection may carry both `JSON` and `SBE` messages—use opcode to distinguish: `opcode 1 = JSON`, `opcode 2 = SBE`.
  * SBE decoding:
  * **MessageHeader** : Each SBE binary frame is "MessageHeader + message body". The header contains `blockLength`, `templateId`, **`schemaId`** , and `version`. You **must read the Header first** when decoding, then choose the Schema and message type by `schemaId` and `templateId` to decode the message body.
  * **Recommended decoding flow** : 
    1. Read the MessageHeader (fixed length) to get `schemaId`, `templateId`, `blockLength`, and `version`.
    2. Choose decoder by `schemaId`: `0` → decode with old schema; `1` → decode with new schema.
    3. Determine the message type by `templateId` (e.g. PublicTrade, OrderBook, Bbo), then decode the message body according to that Schema layout.
  * When using SBE, **only the following channels can be subscribed** ; other channels do not support SBE push. More channels will be added later. 
    * Subscribing to a channel that does not support SBE will return a subscription failure message

Channel | Description  
---|---  
`futures.trades` | Public trades  
`futures.order_book` | Order book (depth)  
`futures.rpi_order_book` | RPI order book (depth)  
`futures.order_book_update` | Order book incremental updates  
`futures.book_ticker` | Best bid/offer (BBO)  
`futures.rpi_bbo` | Rpi Best ask/bid  
`futures.obu` | Order book updates (OBU)  
`futures.rpi_obu` | RPI order book updates (OBU)  
`futures.candlesticks` | Candlesticks  
`futures.tickers` | Tickers  
`futures.usertrades` | User trades  
`futures.positions` | Positions  
`futures.orders` | Orders  
  
Subscription failure when channel does not support SBE:
    
    
    {
      "time": 1770603321,
      "time_ms": 1770603321767,
      "conn_id": "57a8765578ea837e",
      "trace_id": "3c75ba05569b3b292a2f36cfdd90d868",
      "channel": "futures.autoorders",
      "event": "subscribe",
      "payload": [
        "15760812",
        "!all"
      ],
      "error": {
        "code": 2,
        "message": "channel futures.autoorders does not support SBE"
      },
      "result": {
        "status": "fail"
      }
    }
    

#  System API

**Provides system status check, such as ping-pong.**

##  Ping and Pong

**Check Server/Client connectivity.**

**Gate futures contract use the protocol layer ping/pong message.The server will initiate a ping message actively. If the client does not reply, the client will be disconnected.**

[websocket rfc ](https://tools.ietf.org/html/rfc6455)

**if you want to actively detect the connection status, you can send application layer ping message and receive pong message.**

###  Request

  * channel

`futures.ping`

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.ping"}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.ping"}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	ping := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.ping",
    	}
    
    	msg, err := json.Marshal(ping)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    	fmt.Println(string(message))
    }
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	ping := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.ping",
    	}
    
    	msg, err := json.Marshal(ping)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    	fmt.Println(string(message))
    }
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545404023,
      "time_ms": 1545404023123,
      "channel": "futures.pong",
      "event": "",
      "result": null
    }
    

With the request header `timeUnit: microsecond`, pong adds only the outer `time_us`.

`futures.pong`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "time": 1545404023,
      "time_ms": 1545404023123,
      "time_us": 1545404023123456,
      "channel": "futures.pong",
      "event": "",
      "result": null
    }
    

With the request header `timeUnit: microsecond`, pong adds only the outer `time_us`.

`futures.pong`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "time": 1545404023,
      "time_ms": 1545404023123,
      "time_us": 1545404023123456,
      "channel": "futures.pong",
      "event": "",
      "result": null
    }
    

##  Service upgrade notification

When the service is about to shut down for an upgrade, it will push a system notification to connected clients. Clients should reconnect as soon as possible after receiving it.

**Channel:** `futures.system`

**Event:** `update`

Clients can identify a service upgrade notification when `channel` is `futures.system`, `event` is `update`, and `result.type` is `upgrade`.

**`result` format (SystemNotifyDTO):**

Field | Type | Description  
---|---|---  
`type` | String | Notification type, e.g. `upgrade`  
`msg` | String | Message text  
`data` | Object | Optional, extra data  
  
**Example (service upgrade):**
    
    
    {
      "time": 1782378978,
      "time_ms": 1782378978107,
      "channel": "futures.system",
      "event": "update",
      "result": {
        "type": "upgrade",
        "msg": "The connection will soon be closed for a service upgrade. Please reconnect."
      }
    }
    

#  Tickers API

**The ticker is a high level overview of the state of the contract. It shows you the highest, lowest, last trade price. It also includes information such as daily volume and how much the price has moved over the last day.**

##  Tickers subscription

Subscribe`futures contract ticker.`

Subscribe `futures contract ticker.`

###  Request

  * channel

`futures.tickers`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`payload` | Array | Yes | Contract list  

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.tickers","event": "subscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.tickers","event": "subscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.tickers","event":"subscribe","payload":["BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.tickers","event":"subscribe","payload":["BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545404023,
      "time_ms": 1545404023123,
      "channel": "futures.tickers",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Tickers notification

**Notify subscribed contract ticker.**

###  Notify

  * channel

`futures.tickers`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`contract` | String | Futures contract name  
`last` | String | Last price  
`change_percentage` | String | Change percentage  
`funding_rate` | String | Funding rate  
`funding_rate_indicative` | String | Indicative Funding rate in next period. (deprecated. use funding_rate)  
`mark_price` | String | Recent mark price  
`index_price` | String | Index price  
`total_size` | String | Total size  
`volume_24h` | String | Volume 24h  
`quanto_base_rate` | String | Exchange rate of base currency and settlement currency in Quanto contract. Does not exists in contracts of other types  
`volume_24h_btc` | String | Trade volumes in recent 24h in BTC(deprecated, use`volume_24h_base`, `volume_24h_quote`, `volume_24h_settle` instead)  
`volume_24h_usd` | String | Trade volumes in recent 24h in USD(deprecated, use`volume_24h_base`, `volume_24h_quote`, `volume_24h_settle` instead)  
`volume_24h_quote` | String | Trade volume in recent 24h, in quote currency  
`volume_24h_settle` | String | Trade volume in recent 24h, in settle currency  
`volume_24h_base` | String | Trade volume in recent 24h, in base currency  
`low_24h` | String | Lowest trading price in recent 24h  
`high_24h` | String | Highest trading price in recent 24h  
`change_from` | String | Change calculation window, e.g. `24h`  
`change_price` | String | Price change amount  
`price_type` | String | Price type: `last`, `mark`, or `index`  
`t` | Integer | Ticker generation timestamp in milliseconds  
`event_type` | String | `snapshot` on first push after connect; omitted on live updates  
`t_us` | Integer | Same as the `t` field, microsecond precision  

    
    
    {
      "time": 1541659086,
      "time_ms": 1541659086123,
      "channel": "futures.tickers",
      "event": "update",
      "result": [
        {
          "contract": "BTC_USDT",
          "last": "118.4",
          "change_percentage": "0.77",
          "change_from": "24h",
          "change_price": "0.91",
          "funding_rate": "-0.000114",
          "funding_rate_indicative": "0.01875",
          "mark_price": "118.35",
          "index_price": "118.36",
          "total_size": "73648.5",
          "volume_24h": "745487577",
          "volume_24h_btc": "117",
          "volume_24h_usd": "419950",
          "quanto_base_rate": "",
          "volume_24h_quote": "1665006",
          "volume_24h_settle": "178",
          "volume_24h_base": "5526",
          "low_24h": "99.2",
          "high_24h": "132.5",
          "price_type": "last",
          "t": 1541659086123
        }
      ]
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.tickers`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "time": 1541659086,
      "time_ms": 1541659086123,
      "time_us": 1541659086123456,
      "channel": "futures.tickers",
      "event": "update",
      "result": [
        {
          "contract": "BTC_USDT",
          "last": "118.4",
          "change_percentage": "0.77",
          "change_from": "24h",
          "change_price": "0.91",
          "funding_rate": "-0.000114",
          "funding_rate_indicative": "0.01875",
          "mark_price": "118.35",
          "index_price": "118.36",
          "total_size": "73648.5",
          "volume_24h": "745487577",
          "volume_24h_btc": "117",
          "volume_24h_usd": "419950",
          "quanto_base_rate": "",
          "volume_24h_quote": "1665006",
          "volume_24h_settle": "178",
          "volume_24h_base": "5526",
          "low_24h": "99.2",
          "high_24h": "132.5",
          "price_type": "last",
          "t": 1541659086123,
          "t_us": 1541659086123000
        }
      ]
    }
    

##  Cancel subscription

**Notify subscribed contract ticker.**

###  Notify

  * channel

`futures.tickers`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`contract` | String | Futures contract name  
`last` | String | Last price  
`change_percentage` | String | Change percentage  
`funding_rate` | String | Funding rate  
`funding_rate_indicative` | String | Indicative Funding rate in next period. (deprecated. use funding_rate)  
`mark_price` | String | Recent mark price  
`index_price` | String | Index price  
`total_size` | String | Total size  
`volume_24h` | String | Volume 24h  
`quanto_base_rate` | String | Exchange rate of base currency and settlement currency in Quanto contract. Does not exists in contracts of other types  
`volume_24h_btc` | String | Trade volumes in recent 24h in BTC(deprecated, use`volume_24h_base`, `volume_24h_quote`, `volume_24h_settle` instead)  
`volume_24h_usd` | String | Trade volumes in recent 24h in USD(deprecated, use`volume_24h_base`, `volume_24h_quote`, `volume_24h_settle` instead)  
`volume_24h_quote` | String | Trade volume in recent 24h, in quote currency  
`volume_24h_settle` | String | Trade volume in recent 24h, in settle currency  
`volume_24h_base` | String | Trade volume in recent 24h, in base currency  
`low_24h` | String | Lowest trading price in recent 24h  
`high_24h` | String | Highest trading price in recent 24h  
`change_from` | String | Change calculation window, e.g. `24h`  
`change_price` | String | Price change amount  
`price_type` | String | Price type: `last`, `mark`, or `index`  
`t` | Integer | Ticker generation timestamp in milliseconds  
`event_type` | String | `snapshot` on first push after connect; omitted on live updates  
`t_us` | Integer | Same as the `t` field, microsecond precision  

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": 123456,
      "channel": "futures.tickers",
      "event": "unsubscribe",
      "payload": ["BTC_USDT"]
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": 123456,
      "channel": "futures.tickers",
      "event": "unsubscribe",
      "payload": ["BTC_USDT"]
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.tickers`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "time": 1541659086,
      "time_ms": 1541659086123,
      "time_us": 1541659086123456,
      "channel": "futures.tickers",
      "event": "update",
      "result": [
        {
          "contract": "BTC_USDT",
          "last": "118.4",
          "change_percentage": "0.77",
          "change_from": "24h",
          "change_price": "0.91",
          "funding_rate": "-0.000114",
          "funding_rate_indicative": "0.01875",
          "mark_price": "118.35",
          "index_price": "118.36",
          "total_size": "73648.5",
          "volume_24h": "745487577",
          "volume_24h_btc": "117",
          "volume_24h_usd": "419950",
          "quanto_base_rate": "",
          "volume_24h_quote": "1665006",
          "volume_24h_settle": "178",
          "volume_24h_base": "5526",
          "low_24h": "99.2",
          "high_24h": "132.5",
          "price_type": "last",
          "t": 1541659086123,
          "t_us": 1541659086123000
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`contract ticker.`

Unsubscribe `contract ticker.`

###  Request

  * channel

`futures.tickers`

  * event

`unsubscribe`

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": 123456,
      "channel": "futures.tickers",
      "event": "unsubscribe",
      "payload": ["BTC_USDT"]
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": 123456,
      "channel": "futures.tickers",
      "event": "unsubscribe",
      "payload": ["BTC_USDT"]
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    123456,
    		"channel": "futures.tickers",
    		"event":   "unsubscribe",
    		"payload": []string{"BTC_USDT"},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    123456,
    		"channel": "futures.tickers",
    		"event":   "unsubscribe",
    		"payload": []string{"BTC_USDT"},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545404900,
      "time_ms": 1545404900123,
      "channel": "futures.tickers",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Trades API

**This channel sends a trade message whenever a trade occurs at Gate. It includes details of the trade, such as price, amount, time and type.**

##  Trades subscription

Subscribe`trades update notification.`

Subscribe `trades update notification.`

###  Request

  * channel

`futures.trades`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`payload` | Array | Yes | Contract list  

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.trades","event": "subscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.trades","event": "subscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.trades","event":"subscribe","payload":["BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.trades","event":"subscribe","payload":["BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545405058,
      "time_ms": 1545405058123,
      "channel": "futures.trades",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Trades notification

**Notify latest trades update.**

###  Notify

  * channel

`futures.trades`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`contract` | string | Futures contract name  
`size` | string/int | Trades size  
`id` | int | Trades id  
`create_time` | int | Trades msg create time  
`create_time_ms` | int | Trades msg create time in milliseconds  
`create_time_us` | Integer | Same as the `create_time` field, microsecond precision  
`price` | string | Trades price  
`is_internal` | bool | Whether internal trade. Internal trade refers to the takeover of liquidation orders by the insurance fund and ADL users. Since it is not a normal matching on the market depth, the transaction price may deviate, and it will not be recorded in the K-line. If it is not an internal trade, this field will not be returned.  

Positive size means taker is buyer，negative seller
    
    
    {
      "channel": "futures.trades",
      "event": "update",
      "time": 1541503698,
      "time_ms": 1541503698123,
      "result": [
        {
          "size": "-108.5",
          "id": 27753479,
          "create_time": 1545136464,
          "create_time_ms": 1545136464123,
          "price": "96.4",
          "contract": "BTC_USDT",
          "is_internal": true
        }
      ]
    }
    

Without `X-Gate-Size-Decimal: 1` header, `size` is integer (fractional size truncated toward zero):
    
    
    {
      "channel": "futures.trades",
      "event": "update",
      "time": 1541503698,
      "time_ms": 1541503698123,
      "result": [
        {
          "size": -108,
          "id": 27753479,
          "create_time": 1545136464,
          "create_time_ms": 1545136464123,
          "price": "96.4",
          "contract": "BTC_USDT",
          "is_internal": true
        }
      ]
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.trades`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.trades",
      "event": "update",
      "time": 1541503698,
      "time_ms": 1541503698123,
      "time_us": 1541503698123456,
      "result": [
        {
          "size": -108,
          "id": 27753479,
          "create_time": 1545136464,
          "create_time_ms": 1545136464123,
          "create_time_us": 1545136464123000,
          "price": "96.4",
          "contract": "BTC_USDT",
          "is_internal": true
        }
      ]
    }
    

##  Cancel subscription

###  Notify

  * channel

`futures.trades`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`contract` | string | Futures contract name  
`size` | string/int | Trades size  
`id` | int | Trades id  
`create_time` | int | Trades msg create time  
`create_time_ms` | int | Trades msg create time in milliseconds  
`create_time_us` | Integer | Same as the `create_time` field, microsecond precision  
`price` | string | Trades price  
`is_internal` | bool | Whether internal trade. Internal trade refers to the takeover of liquidation orders by the insurance fund and ADL users. Since it is not a normal matching on the market depth, the transaction price may deviate, and it will not be recorded in the K-line. If it is not an internal trade, this field will not be returned.  

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(
      '{"time" : 123456, "channel" : "futures.trades", "event": "subscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send(
      '{"time" : 123456, "channel" : "futures.trades", "event": "subscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.trades`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.trades",
      "event": "update",
      "time": 1541503698,
      "time_ms": 1541503698123,
      "time_us": 1541503698123456,
      "result": [
        {
          "size": -108,
          "id": 27753479,
          "create_time": 1545136464,
          "create_time_ms": 1545136464123,
          "create_time_us": 1545136464123000,
          "price": "96.4",
          "contract": "BTC_USDT",
          "is_internal": true
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`trades update notification.`

Unsubscribe `trades update notification.`

###  Request

  * channel

`futures.trades`

  * event

`unsubscribe`

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(
      '{"time" : 123456, "channel" : "futures.trades", "event": "subscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send(
      '{"time" : 123456, "channel" : "futures.trades", "event": "subscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.trades","event":"subscribe","payload":["BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.trades","event":"subscribe","payload":["BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545404900,
      "time_ms": 1545404900123,
      "channel": "futures.trades",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Order Book API

**The order_book channel allow you to keep track of the state of the Gate order book depth. It is provided on a price aggregated basis, with customizable precision.**

Order book channels for subscription are:

  * `futures.order_book`

Legacy channel, which uses `all` to push full limited-level order book, and `update` to send every order book change event.

  * `futures.rpi_order_book`

Public RPI channel. It uses `all` to push a limited-level order book snapshot. Price accuracy only supports `0`.

  * `futures.book_ticker`

Push best bid and ask in real-time.

  * `futures.rpi_bbo`

Rpi Best ask/bid provides the best bid and ask prices and sizes on the RPI order book.

  * `futures.order_book_update`

Push order book change with user-specified update frequency.

WARNING

Receiving order book update through `futures.order_book` is not recommended to use. `futures.order_book_update` can provide more timely update with less traffic

How to maintain local order book:

  1. Subscribe `futures.order_book_update` with specified level and update frequency, e.g. `["BTC_USDT", "100ms", "100"]` pushes the first 100 levels' update in BTC_USDT order book every 100ms
  2. Cache WebSocket notifications. Every notification use `U` and `u` to tell the first and last update ID since last notification.
  3. Retrieve base order book using REST API, and make sure the order book ID is recorded(referred as `baseID` below) e.g. `https://api.gateio.ws/api/v4/futures/usdt/order_book?contract=BTC_USDT&limit=10&with_id=true` retrieves the 10-level base order book of BTC_USDT
  4. Iterate the cached WebSocket notifications, and find the first one which contains the baseID, i.e. `U <= baseId+1` and `u >= baseId+1`, then start consuming from it. Note that sizes in notifications are all absolute values. Use them to replace original sizes in corresponding price. If size equals to 0, delete the price from the order book.
  5. Dump all notifications which satisfy `u < baseID+1`. If `baseID+1 < first notification U`, it means current base order book falls behind notifications. Start from step 3 to retrieve newer base order book.
  6. If any subsequent notification which satisfy `U > baseID+1` is found, it means some updates are lost. Reconstruct local order book from step 3.

Note:

  * Even if the `a`, `b`, or `asks`, `bids` fields in the WebSocket push message are empty, users must still update the local order book's `id` and `timestamp` to ensure consistency with the server's state.
  * The subscribed `level` (depth) in WebSocket should match the `limit` parameter in the REST snapshot. A mismatch may result in incremental updates failing to fully cover the snapshot levels, leading to misaligned or incomplete local order books.

##  Legacy order book subscription

Subscribe`order_book.`

Subscribe `order_book.`

###  Request

  * channel

`futures.order_book`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`contract` | String | Yes | Contract name  
`limit` | String | Yes | Depth level: 100, 50, 20, 10, 5, 1  
`interval` | String | Yes | Legal intervals: "0"  

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.order_book","event": "subscribe", "payload" : ["BTC_USDT", "20", "0"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.order_book","event": "subscribe", "payload" : ["BTC_USDT", "20", "0"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.order_book","event":"subscribe","payload":["BTC_USDT","20","0"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.order_book","event":"subscribe","payload":["BTC_USDT","20","0"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545405058,
      "time_ms": 1545405058123,
      "channel": "futures.order_book",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Legacy order book notification

**Notify contract order book update information**

###  Notify

  * channel

`futures.order_book`

  * event

`all`

  * params

field | type | description  
---|---|---  
`result` | object | Order book info  
»`t` | Integer | Order book generation timestamp in milliseconds  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`contract` | String | Contract name  
»`id` | Integer | OrderBook id  
»`asks` | Array | OrderBook ask list  
»»`p` | String | Ask price  
»»`s` | String | Ask size  
»`bids` | Array | OrderBook bid List  
»»`p` | String | Bid price  
»»`s` | String | Bid size  
»`l` | String | Depth level (For example, 100 represents a depth update of 100 levels)  

    
    
    {
      "channel": "futures.order_book",
      "event": "all",
      "time": 1541500161,
      "time_ms": 1541500161123,
      "result": {
        "t": 1541500161123,
        "contract": "BTC_USDT",
        "id": 93973511,
        "asks": [
          {
            "p": "97.1",
            "s": "2245.5"
          },
          {
            "p": "97.0",
            "s": "1200"
          }
        ],
        "bids": [
          {
            "p": "96.9",
            "s": "3100.2"
          },
          {
            "p": "96.8",
            "s": "0"
          }
        ],
        "l": "20"
      }
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.order_book`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.order_book",
      "event": "all",
      "time": 1541500161,
      "time_ms": 1541500161123,
      "time_us": 1541500161123456,
      "result": {
        "t": 1541500161123,
        "t_us": 1541500161123000,
        "contract": "BTC_USDT",
        "id": 93973511,
        "asks": [
          {
            "p": "97.1",
            "s": "2245.5"
          },
          {
            "p": "97.0",
            "s": "1200"
          }
        ],
        "bids": [
          {
            "p": "96.9",
            "s": "3100.2"
          },
          {
            "p": "96.8",
            "s": "0"
          }
        ],
        "l": "20"
      }
    }
    

##  Legacy order book unsubscription

**Notify contract order book update information**

###  Notify

  * channel

`futures.order_book`

  * event

`all`

  * params

field | type | description  
---|---|---  
`result` | object | Order book info  
»`t` | Integer | Order book generation timestamp in milliseconds  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`contract` | String | Contract name  
»`id` | Integer | OrderBook id  
»`asks` | Array | OrderBook ask list  
»»`p` | String | Ask price  
»»`s` | String | Ask size  
»`bids` | Array | OrderBook bid List  
»»`p` | String | Bid price  
»»`s` | String | Bid size  
»`l` | String | Depth level (For example, 100 represents a depth update of 100 levels)  

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.order_book","event": "unsubscribe", "payload" : ["BTC_USDT", "20", "0"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.order_book","event": "unsubscribe", "payload" : ["BTC_USDT", "20", "0"]}')
    print(ws.recv())
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.order_book`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.order_book",
      "event": "all",
      "time": 1541500161,
      "time_ms": 1541500161123,
      "time_us": 1541500161123456,
      "result": {
        "t": 1541500161123,
        "t_us": 1541500161123000,
        "contract": "BTC_USDT",
        "id": 93973511,
        "asks": [
          {
            "p": "97.1",
            "s": "2245.5"
          },
          {
            "p": "97.0",
            "s": "1200"
          }
        ],
        "bids": [
          {
            "p": "96.9",
            "s": "3100.2"
          },
          {
            "p": "96.8",
            "s": "0"
          }
        ],
        "l": "20"
      }
    }
    

##  Legacy order book unsubscription

Unsubscribe`specified contract order book.`

Unsubscribe `specified contract order book.`

###  Request

  * channel

`futures.order_book`

  * event

`unsubscribe`

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.order_book","event": "unsubscribe", "payload" : ["BTC_USDT", "20", "0"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.order_book","event": "unsubscribe", "payload" : ["BTC_USDT", "20", "0"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.order_book","event":"unsubscribe","payload":["BTC_USDT","20","0"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.order_book","event":"unsubscribe","payload":["BTC_USDT","20","0"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545445847,
      "time_ms": 1545445847123,
      "channel": "futures.order_book",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Best ask/bid subscription

Subscribe`book_ticker.`

Subscribe `book_ticker.`

###  Request

  * channel

`futures.book_ticker`

  * event

`subscribe`

  * params

`payload` is an array contains contracts interested.

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.book_ticker","event": "subscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.book_ticker","event": "subscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.book_ticker","event":"subscribe","payload":["BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.book_ticker","event":"subscribe","payload":["BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545405058,
      "time_ms": 1545405058123,
      "channel": "futures.book_ticker",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Best ask/bid notification

If `a` is empty string, it means empty asks; if `b` is empty string, it means empty bids.

**Notify contract order book best bid and ask**

###  Notify

  * channel

`futures.book_ticker`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | object | Best bid and ask  
»`t` | Integer | Book ticker generated timestamp in milliseconds  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`u` | String | Order book update ID  
»`s` | String | Contract name  
»`b` | String | Best bid price. If no bids, it's empty string  
»`B` | String/Integer | Best bid size. If no bids, it will be 0  
»`a` | String | Best ask price. If no asks, it's empty string  
»`A` | String/Integer | Best ask size. If no asks, it will be 0  

    
    
    {
      "time": 1615366379,
      "time_ms": 1615366379123,
      "channel": "futures.book_ticker",
      "event": "update",
      "result": {
        "t": 1615366379123,
        "u": 2517661076,
        "s": "BTC_USDT",
        "b": "54696.6",
        "B": "37000.5",
        "a": "54696.7",
        "A": "47061.2"
      }
    }
    

Without `X-Gate-Size-Decimal: 1` header, `B` and `A` are integers:
    
    
    {
      "time": 1615366379,
      "time_ms": 1615366379123,
      "channel": "futures.book_ticker",
      "event": "update",
      "result": {
        "t": 1615366379123,
        "u": 2517661076,
        "s": "BTC_USDT",
        "b": "54696.6",
        "B": 37000,
        "a": "54696.7",
        "A": 47061
      }
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.book_ticker`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "time": 1615366379,
      "time_ms": 1615366379123,
      "time_us": 1615366379123456,
      "channel": "futures.book_ticker",
      "event": "update",
      "result": {
        "t": 1615366379123,
        "t_us": 1615366379123000,
        "u": 2517661076,
        "s": "BTC_USDT",
        "b": "54696.6",
        "B": 37000,
        "a": "54696.7",
        "A": 47061
      }
    }
    

##  Best ask/bid unsubscription

**Notify contract order book best bid and ask**

###  Notify

  * channel

`futures.book_ticker`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | object | Best bid and ask  
»`t` | Integer | Book ticker generated timestamp in milliseconds  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`u` | String | Order book update ID  
»`s` | String | Contract name  
»`b` | String | Best bid price. If no bids, it's empty string  
»`B` | String/Integer | Best bid size. If no bids, it will be 0  
»`a` | String | Best ask price. If no asks, it's empty string  
»`A` | String/Integer | Best ask size. If no asks, it will be 0  

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.book_ticker","event": "unsubscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.book_ticker","event": "unsubscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.book_ticker`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "time": 1615366379,
      "time_ms": 1615366379123,
      "time_us": 1615366379123456,
      "channel": "futures.book_ticker",
      "event": "update",
      "result": {
        "t": 1615366379123,
        "t_us": 1615366379123000,
        "u": 2517661076,
        "s": "BTC_USDT",
        "b": "54696.6",
        "B": 37000,
        "a": "54696.7",
        "A": 47061
      }
    }
    

##  Best ask/bid unsubscription

Unsubscribe`specified contract order book.`

Unsubscribe `specified contract order book.`

###  Request

  * channel

`futures.book_ticker`

  * event

`unsubscribe`

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.book_ticker","event": "unsubscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.book_ticker","event": "unsubscribe", "payload" : ["BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.book_ticker","event":"unsubscribe","payload":["BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.book_ticker","event":"unsubscribe","payload":["BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545445847,
      "time_ms": 1545445847123,
      "channel": "futures.book_ticker",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Order book update subscription

Subscribe`order_book_update.`

Subscribe `order_book_update.`

###  Request

  * channel

`futures.order_book_update`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`contract` | String | Yes | Contract name  
`frequency` | String | Yes | Update frequency,`20ms` or `100ms`  
`level` | String | No | Optional depth level interested. Only updates within are notified. Allowed values: "100", "50", "20";`20ms` only Allowed "20"  

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.order_book_update","event": "subscribe", "payload" : ["BTC_USDT", "100ms", "100"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.order_book_update","event": "subscribe", "payload" : ["BTC_USDT", "100ms", "100"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.order_book_update","event":"subscribe","payload":["BTC_USDT", "100ms", "100"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.order_book_update","event":"subscribe","payload":["BTC_USDT", "100ms", "100"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545405058,
      "time_ms": 1545405058123,
      "channel": "futures.order_book_update",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Order book update notification

**Notify contract order book update**

###  Notify

  * channel

`futures.order_book_update`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Object | Changed asks and bids since last update  
»`t` | Integer | Order book generation timestamp in milliseconds  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`full` | Boolean | `true` indicates a full depth snapshot (e.g., if the subscribed `level` is 100, the pushed data will contain 100 levels of depth). Upon receiving this, the user should replace the local order book with the provided data.`false` indicates incremental depth updates. When the value is `false`, this field is omitted from the message  
»`s` | String | Contract name  
»`U` | Integer | First order book update ID since last update  
»`u` | Integer | Last order book update ID since last update  
»`b` | Array | Changed bids  
»»`p` | String | Changed price  
»»`s` | String/Integer | Absolute size value after change. If 0, remove this price from order book  
»`a` | Array | Changed asks  
»»`p` | String | Changed price  
»»`s` | String/Integer | Absolute size value after change. If 0, remove this price from order book  
»`l` | String | Depth level (For example, 100 represents a depth update of 100 levels)  

    
    
    {
      "time": 1615366381,
      "time_ms": 1615366381123,
      "channel": "futures.order_book_update",
      "event": "update",
      "result": {
        "t": 1615366381417,
        "s": "BTC_USDT",
        "U": 2517661101,
        "u": 2517661113,
        "b": [
          {
            "p": "54672.1",
            "s": "0"
          },
          {
            "p": "54664.5",
            "s": "58794.5"
          }
        ],
        "a": [
          {
            "p": "54743.6",
            "s": "0"
          },
          {
            "p": "54742",
            "s": "95.2"
          }
        ],
        "l": "100"
      }
    }
    

Without `X-Gate-Size-Decimal: 1` header, level `s` is integer:
    
    
    {
      "time": 1615366381,
      "time_ms": 1615366381123,
      "channel": "futures.order_book_update",
      "event": "update",
      "result": {
        "t": 1615366381417,
        "s": "BTC_USDT",
        "U": 2517661101,
        "u": 2517661113,
        "b": [
          {"p": "54672.1", "s": 0},
          {"p": "54664.5", "s": 58794}
        ],
        "a": [
          {"p": "54743.6", "s": 0},
          {"p": "54742", "s": 95}
        ],
        "l": "100"
      }
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.order_book_update`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "time": 1615366381,
      "time_ms": 1615366381123,
      "time_us": 1615366381123456,
      "channel": "futures.order_book_update",
      "event": "update",
      "result": {
        "t": 1615366381417,
        "t_us": 1615366381417000,
        "s": "BTC_USDT",
        "U": 2517661101,
        "u": 2517661113,
        "b": [
          {
            "p": "54672.1",
            "s": 0
          },
          {
            "p": "54664.5",
            "s": 58794
          }
        ],
        "a": [
          {
            "p": "54743.6",
            "s": 0
          },
          {
            "p": "54742",
            "s": 95
          }
        ],
        "l": "100"
      }
    }
    

##  Order book update unsubscription

**Notify contract order book update**

###  Notify

  * channel

`futures.order_book_update`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Object | Changed asks and bids since last update  
»`t` | Integer | Order book generation timestamp in milliseconds  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`full` | Boolean | `true` indicates a full depth snapshot (e.g., if the subscribed `level` is 100, the pushed data will contain 100 levels of depth). Upon receiving this, the user should replace the local order book with the provided data.`false` indicates incremental depth updates. When the value is `false`, this field is omitted from the message  
»`s` | String | Contract name  
»`U` | Integer | First order book update ID since last update  
»`u` | Integer | Last order book update ID since last update  
»`b` | Array | Changed bids  
»»`p` | String | Changed price  
»»`s` | String/Integer | Absolute size value after change. If 0, remove this price from order book  
»`a` | Array | Changed asks  
»»`p` | String | Changed price  
»»`s` | String/Integer | Absolute size value after change. If 0, remove this price from order book  
»`l` | String | Depth level (For example, 100 represents a depth update of 100 levels)  

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(
      '{"time" : 123456, "channel" : "futures.order_book_update", "event": "unsubscribe", "payload" : ["BTC_USDT", "100ms"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send(
      '{"time" : 123456, "channel" : "futures.order_book_update", "event": "unsubscribe", "payload" : ["BTC_USDT", "100ms"]}')
    print(ws.recv())
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.order_book_update`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "time": 1615366381,
      "time_ms": 1615366381123,
      "time_us": 1615366381123456,
      "channel": "futures.order_book_update",
      "event": "update",
      "result": {
        "t": 1615366381417,
        "t_us": 1615366381417000,
        "s": "BTC_USDT",
        "U": 2517661101,
        "u": 2517661113,
        "b": [
          {
            "p": "54672.1",
            "s": 0
          },
          {
            "p": "54664.5",
            "s": 58794
          }
        ],
        "a": [
          {
            "p": "54743.6",
            "s": 0
          },
          {
            "p": "54742",
            "s": 95
          }
        ],
        "l": "100"
      }
    }
    

##  Order book update unsubscription

Unsubscribe`specified contract order book.`

Unsubscribe `specified contract order book.`

###  Request

  * channel

`futures.order_book_update`

  * event

`unsubscribe`

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(
      '{"time" : 123456, "channel" : "futures.order_book_update", "event": "unsubscribe", "payload" : ["BTC_USDT", "100ms"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send(
      '{"time" : 123456, "channel" : "futures.order_book_update", "event": "unsubscribe", "payload" : ["BTC_USDT", "100ms"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.order_book_update","event":"unsubscribe","payload":["BTC_USDT", "100ms"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.order_book_update","event":"unsubscribe","payload":["BTC_USDT", "100ms"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545445847,
      "time_ms": 1545445847123,
      "channel": "futures.order_book_update",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  RPI Order Book API

`futures.rpi_order_book`

Pushes a full snapshot of the RPI order book. This is a public channel.

The subscription payload and notification fields match `futures.order_book`. Price accuracy only supports `"0"`. Notifications use `event` `all`.

SBE reuses the `orderBook` template (templateId=`4`). The `channel` field in the frame is `futures.rpi_order_book`.

##  RPI order book subscription

Subscribe`to the RPI order book.`

Subscribe `to the RPI order book.`

###  Request

  * channel

`futures.rpi_order_book`

  * event

`subscribe`

  * params

RequestName | Type | Required | Description  
---|---|---|---  
`contract` | String | Required | Contract name  
`limit` | String | Required | Depth level: 100, 50, 20, 10, 5  
`interval` | String | Required | Price accuracy. Only `"0"` is supported  
  
Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.rpi_order_book","event": "subscribe", "payload" : ["BTC_USDT", "20", "0"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.rpi_order_book","event": "subscribe", "payload" : ["BTC_USDT", "20", "0"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"net/http"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.rpi_order_book","event":"subscribe","payload":["BTC_USDT","20","0"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"net/http"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.rpi_order_book","event":"subscribe","payload":["BTC_USDT","20","0"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The command above returns JSON structured like this:
    
    
    {
      "time": 1545405058,
      "time_ms": 1545405058123,
      "channel": "futures.rpi_order_book",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  RPI order book notification

**RPI full order book notification**

###  Notification parameters

  * channel

`futures.rpi_order_book`

  * event

`all`

  * params

Notification parametersName | Type | Description  
---|---|---  
`result` | object | Order book  
»`t` | Integer | Order book generation timestamp in milliseconds  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`contract` | String | Contract name  
»`id` | Integer | Order book ID  
»`asks` | Array | Ask levels  
»»`p` | String | Price  
»»`s` | String | Size  
»`bids` | Array | Bid levels  
»»`p` | String | Price  
»»`s` | String | Size  
»`l` | String | Depth level. For example, `20` means 20 levels  
      
    
    {
      "channel": "futures.rpi_order_book",
      "event": "all",
      "time": 1541500161,
      "time_ms": 1541500161123,
      "result": {
        "t": 1541500161123,
        "contract": "BTC_USDT",
        "id": 93973511,
        "asks": [
          {
            "p": "97.1",
            "s": "2245.5"
          }
        ],
        "bids": [
          {
            "p": "96.9",
            "s": "3100.2"
          }
        ],
        "l": "20"
      }
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.rpi_order_book`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.rpi_order_book",
      "event": "all",
      "time": 1541500161,
      "time_ms": 1541500161123,
      "time_us": 1541500161123456,
      "result": {
        "t": 1541500161123,
        "t_us": 1541500161123000,
        "contract": "BTC_USDT",
        "id": 93973511,
        "asks": [
          {
            "p": "97.1",
            "s": "2245.5"
          }
        ],
        "bids": [
          {
            "p": "96.9",
            "s": "3100.2"
          }
        ],
        "l": "20"
      }
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.rpi_order_book`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.rpi_order_book",
      "event": "all",
      "time": 1541500161,
      "time_ms": 1541500161123,
      "time_us": 1541500161123456,
      "result": {
        "t": 1541500161123,
        "t_us": 1541500161123000,
        "contract": "BTC_USDT",
        "id": 93973511,
        "asks": [
          {
            "p": "97.1",
            "s": "2245.5"
          }
        ],
        "bids": [
          {
            "p": "96.9",
            "s": "3100.2"
          }
        ],
        "l": "20"
      }
    }
    

##  RPI order book unsubscription

Unsubscribe`from the RPI order book of a contract.`

Unsubscribe `from the RPI order book of a contract.`

###  Request

  * channel

`futures.rpi_order_book`

  * event

`unsubscribe`

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.rpi_order_book","event": "unsubscribe", "payload" : ["BTC_USDT", "20", "0"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.rpi_order_book","event": "unsubscribe", "payload" : ["BTC_USDT", "20", "0"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"net/http"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.rpi_order_book","event":"unsubscribe","payload":["BTC_USDT","20","0"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"net/http"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.rpi_order_book","event":"unsubscribe","payload":["BTC_USDT","20","0"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

#  Order Book V2 API

**Provide a faster method for retrieving depth information**

`futures.obu` and `futures.rpi_obu` both use these rules to maintain a local order book. See RPI Order Book V2 for `futures.rpi_obu`.

##  Maintain local depth

Note:

  1. Full Depth Snapshot Push (`full=true`):When the channel pushes full depth data, the local depth should be completely replaced with the received data. Additionally, the `depth ID` should be updated to the value of the `u` field in the message. Note that the server may send full depth snapshots multiple times. 
     1. The first message pushed after subscribing to this channel is a full depth snapshot.
  2. Incremental Depth Push (`full=false`):Incremental messages do not include the full field. Instead, each message contains the fields `U` (starting depth ID) and `u` (ending depth ID). 
     1. If `U` equals the local `depth ID` \+ `1`, it indicates a continuous depth update: 
        1. Replace the local depth ID with the value of `u` from the message.
        2. If `a` (asks) and `b` (bids) in the update are not empty, update the corresponding bid and ask depth levels based on price.(Each `level[0]` represents the price, and `level[1]` represents the quantity.)If `level[1]` is `"0"`, the corresponding price level should be removed from the order book.
     2. If `U` ≠ local `depth ID` \+ `1`, the depth data is not continuous. In this case, you must unsubscribe from the market and resubscribe to retrieve the initial depth snapshot.
  3. Subscription Limitations:For the same contract’s depth stream, a single connection is allowed to subscribe only once. Duplicate subscription attempts will result in an error. Example of a failed attempt:

    
    
    {
      "time": 1747391482,
      "time_ms": 1747391482960,
      "id": 1,
      "conn_id": "d9db9373dc5e081e",
      "trace_id": "ee001938590e183db957bd5ba71651c0",
      "channel": "futures.obu",
      "event": "subscribe",
      "payload": [
        "ob.BTC_USDT.400"
      ],
      "error": {
        "code": 2,
        "message": "Alert sub ob.BTC_USDT.400"
      },
      "result": {
        "status": "fail"
      }
    }
    

##  Order book V2 subscription

###  Request

  * channel

`futures.obu`

  * event

`subscribe`

  * params

`payload`It is a list containing stream names. The format is: ob.{symbol}.{level}; for example, ob.BTC_USDT.400, ob.BTC_USDT.50

The `level` enum values are: 400, 50; Update frequency: 400-level updates every 100 ms; 50-level updates every 20 ms.

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.obu",
            "event": "subscribe", "payload" : ["ob.BTC_USDT.400"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.obu",
            "event": "subscribe", "payload" : ["ob.BTC_USDT.400"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time" : 123456, "channel" : "futures.obu", "event": "subscribe", "payload" : ["ob.BTC_USDT.400"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time" : 123456, "channel" : "futures.obu", "event": "subscribe", "payload" : ["ob.BTC_USDT.400"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1747391482,
      "time_ms": 1747391482384,
      "id": 1,
      "conn_id": "d9db9373dc5e081e",
      "trace_id": "ee001938590e183db957bd5ba71651c0",
      "channel": "futures.obu",
      "event": "subscribe",
      "payload": [
        "ob.BTC_USDT.400"
      ],
      "result": {
        "status": "success"
      }
    }
    

##  Order book V2 update notification

**Notify contract order book v2 update**

###  Notify

  * channel

`futures.obu`

  * event

`update`

  * params

Notifyfield | type | description  
---|---|---  
`result` | Object | Ask and bid price changes since the previous update  
»`t` | Integer | Order book generation timestamp (in milliseconds)  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`full` | Boolean | `true` indicates a full depth snapshot; `false` indicates incremental depth updates. When the value is `false`, this field is omitted from the message  
»`s` | String | Name of the depth stream  
»`U` | Integer | Starting order book update ID of this update  
»`u` | Integer | Ending order book update ID of this update  
»`b` | `Array[OrderBookArray]` | Bids updates since the last update  
»» OrderBookArray | `Array[String]` | An array pair [Price, Amount]; if Amount = 0, the corresponding entry should be removed from the local depth.  
»`a` | `Array[OrderBookArray]` | Asks updates since the last update  
»» OrderBookArray | `Array[String]` | An array pair [Price, Amount]; if Amount = 0, the corresponding entry should be removed from the local depth.  
  
Example of full depth push:
    
    
    {
    	"channel": "futures.obu",
    	"result": {
    		"t": 1743673026995,
    		"full": true,
    		"s": "ob.BTC_USDT.400",
    		"u": 79072179673,
    		"b": [
    			["83705.9", "30166"]
    		],
    		"a": [
    			["83706", "4208"]
    		]
    	},
    	"time_ms": 1743673026999
    }
    

Example of incremental push:
    
    
    {
    	"channel": "futures.obu",
    	"result": {
    		"t": 1743673027017,
    		"s": "ob.BTC_USDT.400",
    		"U": 79072179674,
    		"u": 79072179694,
    		"b": [
    			["83702.2", "62"],
    			["83702.1", "0"],
    			["83702", "0"],
    			["83685.6", "120"],
    			["83685", "239"]
    		]
    	},
    	"time_ms": 1743673027020
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.obu`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.obu",
      "result": {
        "t": 1743673027017,
        "t_us": 1743673027017000,
        "s": "ob.BTC_USDT.400",
        "U": 79072179674,
        "u": 79072179694,
        "b": [
          [
            "83702.2",
            "62"
          ],
          [
            "83702.1",
            "0"
          ],
          [
            "83702",
            "0"
          ],
          [
            "83685.6",
            "120"
          ],
          [
            "83685",
            "239"
          ]
        ]
      },
      "time_ms": 1743673027020,
      "time_us": 1743673027020456
    }
    

##  Order book V2 update unsubscription

**Notify contract order book v2 update**

###  Notify

  * channel

`futures.obu`

  * event

`update`

  * params

Notifyfield | type | description  
---|---|---  
`result` | Object | Ask and bid price changes since the previous update  
»`t` | Integer | Order book generation timestamp (in milliseconds)  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`full` | Boolean | `true` indicates a full depth snapshot; `false` indicates incremental depth updates. When the value is `false`, this field is omitted from the message  
»`s` | String | Name of the depth stream  
»`U` | Integer | Starting order book update ID of this update  
»`u` | Integer | Ending order book update ID of this update  
»`b` | `Array[OrderBookArray]` | Bids updates since the last update  
»» OrderBookArray | `Array[String]` | An array pair [Price, Amount]; if Amount = 0, the corresponding entry should be removed from the local depth.  
»`a` | `Array[OrderBookArray]` | Asks updates since the last update  
»» OrderBookArray | `Array[String]` | An array pair [Price, Amount]; if Amount = 0, the corresponding entry should be removed from the local depth.  
  
Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(
      '{"time" : 123456, "channel" : "futures.obu", "event": "unsubscribe", "payload" : ["ob.BTC_USDT.400"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send(
      '{"time" : 123456, "channel" : "futures.obu", "event": "unsubscribe", "payload" : ["ob.BTC_USDT.400"]}')
    print(ws.recv())
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.obu`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.obu",
      "result": {
        "t": 1743673027017,
        "t_us": 1743673027017000,
        "s": "ob.BTC_USDT.400",
        "U": 79072179674,
        "u": 79072179694,
        "b": [
          [
            "83702.2",
            "62"
          ],
          [
            "83702.1",
            "0"
          ],
          [
            "83702",
            "0"
          ],
          [
            "83685.6",
            "120"
          ],
          [
            "83685",
            "239"
          ]
        ]
      },
      "time_ms": 1743673027020,
      "time_us": 1743673027020456
    }
    

##  Order book V2 update unsubscription

Unsubscribe`specified contract order book v2`

Unsubscribe `specified contract order book v2`

###  Request

  * channel

`futures.obu`

  * event

`unsubscribe`

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(
      '{"time" : 123456, "channel" : "futures.obu", "event": "unsubscribe", "payload" : ["ob.BTC_USDT.400"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send(
      '{"time" : 123456, "channel" : "futures.obu", "event": "unsubscribe", "payload" : ["ob.BTC_USDT.400"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time" : 123456, "channel" : "futures.obu", "event": "unsubscribe", "payload" : ["ob.BTC_USDT.400"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time" : 123456, "channel" : "futures.obu", "event": "unsubscribe", "payload" : ["ob.BTC_USDT.400"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1743673617,
      "time_ms": 1743673617242,
      "id": 1,
      "conn_id": "7b06ff199a98ab0e",
      "trace_id": "8f86e4021a84440e502f73fde5b94918",
      "channel": "futures.obu",
      "event": "unsubscribe",
      "payload": ["ob.BTC_USDT.400"],
      "result": {
        "status": "success"
      }
    }
    

#  RPI Order Book V2 API

`futures.rpi_obu`

Pushes full snapshots and incremental updates of the RPI order book. This is a public channel.

The message structure and the rules for maintaining a local order book are the same as Order Book V2. The stream name prefix is `rpi_ob.`.

SBE reuses the `obu` template (templateId=`3`). The `channel` field in the frame is `futures.rpi_obu`.

##  RPI order book V2 subscription

###  Request

  * channel

`futures.rpi_obu`

  * event

`subscribe`

  * params

`payload` is a list of stream names. Format: `rpi_ob.{symbol}.{level}`, for example `rpi_ob.BTC_USDT.400` and `rpi_ob.BTC_USDT.50`.

`level` is `400` or `50`. Update frequency: 100ms for 400 levels, 20ms for 50 levels.

The first notification after a successful subscription is a full snapshot (`full=true`). Later notifications are incremental. A connection can subscribe to the same stream only once.

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.rpi_obu",
            "event": "subscribe", "payload" : ["rpi_ob.BTC_USDT.400"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.rpi_obu",
            "event": "subscribe", "payload" : ["rpi_ob.BTC_USDT.400"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"net/http"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time" : 123456, "channel" : "futures.rpi_obu", "event": "subscribe", "payload" : ["rpi_ob.BTC_USDT.400"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"net/http"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time" : 123456, "channel" : "futures.rpi_obu", "event": "subscribe", "payload" : ["rpi_ob.BTC_USDT.400"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The command above returns JSON structured like this:
    
    
    {
      "time": 1747391482,
      "time_ms": 1747391482384,
      "id": 1,
      "conn_id": "d9db9373dc5e081e",
      "trace_id": "ee001938590e183db957bd5ba71651c0",
      "channel": "futures.rpi_obu",
      "event": "subscribe",
      "payload": [
        "rpi_ob.BTC_USDT.400"
      ],
      "result": {
        "status": "success"
      }
    }
    

##  RPI order book V2 notification

**RPI order book V2 notification**

###  Notification parameters

  * channel

`futures.rpi_obu`

  * event

`update`

  * params

Notification parametersName | Type | Description  
---|---|---  
`result` | Object | Changed asks and bids since the last update  
»`t` | Integer | Order book generation timestamp in milliseconds  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`full` | Boolean | `true` means a full snapshot. Incremental updates omit this field  
»`s` | String | Stream name, for example `rpi_ob.BTC_USDT.400`  
»`U` | Integer | First order book update ID in this notification  
»`u` | Integer | Last order book update ID in this notification  
»`b` | `Array[OrderBookArray]` | Bid updates since the last notification  
»» OrderBookArray | `Array[String]` | [Price, Amount] pair. Remove the price when Amount is `0`  
»`a` | `Array[OrderBookArray]` | Ask updates since the last notification  
»» OrderBookArray | `Array[String]` | [Price, Amount] pair. Remove the price when Amount is `0`  
  
Full snapshot:
    
    
    {
    	"channel": "futures.rpi_obu",
    	"result": {
    		"t": 1743673026995,
    		"full": true,
    		"s": "rpi_ob.BTC_USDT.400",
    		"u": 79072179673,
    		"b": [
    			["83705.9", "30166"]
    		],
    		"a": [
    			["83706", "4208"]
    		]
    	},
    	"time_ms": 1743673026999
    }
    

Incremental update:
    
    
    {
    	"channel": "futures.rpi_obu",
    	"result": {
    		"t": 1743673027017,
    		"s": "rpi_ob.BTC_USDT.400",
    		"U": 79072179674,
    		"u": 79072179694,
    		"b": [
    			["83702.2", "62"],
    			["83702.1", "0"]
    		]
    	},
    	"time_ms": 1743673027020
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.rpi_obu`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.rpi_obu",
      "result": {
        "t": 1743673027017,
        "t_us": 1743673027017000,
        "s": "rpi_ob.BTC_USDT.400",
        "U": 79072179674,
        "u": 79072179694,
        "b": [
          [
            "83702.2",
            "62"
          ],
          [
            "83702.1",
            "0"
          ]
        ]
      },
      "time_ms": 1743673027020,
      "time_us": 1743673027020456
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.rpi_obu`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.rpi_obu",
      "result": {
        "t": 1743673027017,
        "t_us": 1743673027017000,
        "s": "rpi_ob.BTC_USDT.400",
        "U": 79072179674,
        "u": 79072179694,
        "b": [
          [
            "83702.2",
            "62"
          ],
          [
            "83702.1",
            "0"
          ]
        ]
      },
      "time_ms": 1743673027020,
      "time_us": 1743673027020456
    }
    

##  RPI order book V2 unsubscription

Unsubscribe`from the RPI order book V2 stream of a contract.`

Unsubscribe `from the RPI order book V2 stream of a contract.`

###  Request

  * channel

`futures.rpi_obu`

  * event

`unsubscribe`

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(
      '{"time" : 123456, "channel" : "futures.rpi_obu", "event": "unsubscribe", "payload" : ["rpi_ob.BTC_USDT.400"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send(
      '{"time" : 123456, "channel" : "futures.rpi_obu", "event": "unsubscribe", "payload" : ["rpi_ob.BTC_USDT.400"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"net/http"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time" : 123456, "channel" : "futures.rpi_obu", "event": "unsubscribe", "payload" : ["rpi_ob.BTC_USDT.400"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"net/http"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time" : 123456, "channel" : "futures.rpi_obu", "event": "unsubscribe", "payload" : ["rpi_ob.BTC_USDT.400"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

#  Rpi Best ask/bid

`futures.rpi_bbo`

Pushes the best bid and ask prices and corresponding sizes on the RPI order book. This is a public channel.

Quotes may differ from `futures.book_ticker`.

**Update speed:** Typically `10ms` for JSON and PB and `200µs` for SBE. A new quote is sent immediately if a full interval has elapsed since the last push.

**Drop policy:** Only the latest pending quote is kept for each contract. Intermediate updates are discarded, as are quotes whose update ID (`u`) is less than or equal to the highest ID already received for that contract. No message is sent if there is no new quote. Update IDs may have gaps.

SBE reuses the `bbo` template (templateId=`1`). The `channel` field in the frame is `futures.rpi_bbo`. SBE sends updates only when both sides have quotes.

In PB v1, read the `rpi_bbo` field (number `108`) of `WsEnvelope` as a `BookTicker`. On a one-sided book, the price and size mantissas for the missing side are omitted.

##  Rpi Best ask/bid subscription

Subscribe`to the best bid and ask on the RPI order book.`

Subscribe `to the best bid and ask on the RPI order book.`

###  Request

  * channel

`futures.rpi_bbo`

  * event

`subscribe`

  * params

RequestName | Type | Required | Description  
---|---|---|---  
`payload` | `Array[String]` | Required | List of contract names  
  
Code example
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(json.dumps({
        "time": int(time.time()),
        "id": 1001,
        "channel": "futures.rpi_bbo",
        "event": "subscribe",
        "payload": ["BTC_USDT", "ETH_USDT"]
    }))
    print(ws.recv())
    

Code example
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond", "X-Gate-Size-Decimal": "1"})
    ws.send(json.dumps({
        "time": int(time.time()),
        "id": 1001,
        "channel": "futures.rpi_bbo",
        "event": "subscribe",
        "payload": ["BTC_USDT", "ETH_USDT"]
    }))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, nil)
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	subscribe := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"id":      1001,
    		"channel": "futures.rpi_bbo",
    		"event":   "subscribe",
    		"payload": []string{"BTC_USDT", "ETH_USDT"},
    	}
    
    	msg, err := json.Marshal(subscribe)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    	fmt.Println(string(message))
    }
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"net/http"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	subscribe := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"id":      1001,
    		"channel": "futures.rpi_bbo",
    		"event":   "subscribe",
    		"payload": []string{"BTC_USDT", "ETH_USDT"},
    	}
    
    	msg, err := json.Marshal(subscribe)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    	fmt.Println(string(message))
    }
    

The command above returns JSON structured like this:
    
    
    {
      "time": 1780000000,
      "time_ms": 1780000000050,
      "id": 1001,
      "channel": "futures.rpi_bbo",
      "event": "subscribe",
      "payload": ["BTC_USDT", "ETH_USDT"],
      "result": {
        "status": "success"
      }
    }
    

##  Rpi Best ask/bid notification

**Rpi Best ask/bid notification**

###  Notification parameters

  * channel

`futures.rpi_bbo`

  * event

`update`

  * params

Notification parametersName | Type | Description  
---|---|---  
`result` | object | Best bid and ask on the RPI order book  
»`t` | Integer | Book ticker generated timestamp in milliseconds  
»`t_us` | Integer | Same as the `t` field, microsecond precision  
»`u` | Integer | Order book update ID  
»`s` | String | Contract name  
»`b` | String | Best bid price  
»`B` | String/Integer | Best bid size  
»`a` | String | Best ask price  
»`A` | String/Integer | Best ask size  
  
Sizes are in contracts. By default, `B` and `A` are integers with any fractional part truncated. To receive decimal strings with the full size, set `X-Gate-Size-Decimal: 1` during the handshake.

On a one-sided book, the missing price is `""`. The corresponding size is omitted by default and is `""` in decimal mode.
    
    
    {
      "time": 1780000000,
      "time_ms": 1780000000126,
      "channel": "futures.rpi_bbo",
      "event": "update",
      "result": {
        "t": 1780000000123,
        "u": 48733182,
        "s": "BTC_USDT",
        "b": "96500.10",
        "B": 17,
        "a": "96500.20",
        "A": 23
      }
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.rpi_bbo`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond", "X-Gate-Size-Decimal": "1"})
    
    
    
    {
      "time": 1780000000,
      "time_ms": 1780000000126,
      "time_us": 1780000000126789,
      "channel": "futures.rpi_bbo",
      "event": "update",
      "result": {
        "t": 1780000000123,
        "t_us": 1780000000123456,
        "u": 48733182,
        "s": "BTC_USDT",
        "b": "96500.10",
        "B": "17.25",
        "a": "96500.20",
        "A": "23.875"
      }
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.rpi_bbo`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}},
    )
    
    
    
    {
      "time": 1780000000,
      "time_ms": 1780000000126,
      "time_us": 1780000000126789,
      "channel": "futures.rpi_bbo",
      "event": "update",
      "result": {
        "t": 1780000000123,
        "t_us": 1780000000123456,
        "u": 48733182,
        "s": "BTC_USDT",
        "b": "96500.10",
        "B": "17.25",
        "a": "96500.20",
        "A": "23.875"
      }
    }
    

##  Rpi Best ask/bid unsubscription

Unsubscribe`from the best bid and ask on the RPI order book for a contract.`

Unsubscribe `from the best bid and ask on the RPI order book for a contract.`

###  Request

  * channel

`futures.rpi_bbo`

  * event

`unsubscribe`

  * params

Send the request on the same connection. `payload` lists the contract names to unsubscribe from.

Code example
    
    
    ws.send(json.dumps({
        "time": int(time.time()),
        "id": 1002,
        "channel": "futures.rpi_bbo",
        "event": "unsubscribe",
        "payload": ["BTC_USDT"]
    }))
    print(ws.recv())
    

Code example
    
    
    ws.send(json.dumps({
        "time": int(time.time()),
        "id": 1002,
        "channel": "futures.rpi_bbo",
        "event": "unsubscribe",
        "payload": ["BTC_USDT"]
    }))
    print(ws.recv())
    

Code example
    
    
    err = conn.WriteJSON(map[string]interface{}{
    	"time":    time.Now().Unix(),
    	"id":      1002,
    	"channel": "futures.rpi_bbo",
    	"event":   "unsubscribe",
    	"payload": []string{"BTC_USDT"},
    })
    if err != nil {
    	log.Fatal("write message error:", err)
    }
    

Code example
    
    
    err = conn.WriteJSON(map[string]interface{}{
    	"time":    time.Now().Unix(),
    	"id":      1002,
    	"channel": "futures.rpi_bbo",
    	"event":   "unsubscribe",
    	"payload": []string{"BTC_USDT"},
    })
    if err != nil {
    	log.Fatal("write message error:", err)
    }
    

#  Candlesticks API

**Provides a way to access charting candlestick info.**

##  Candlesticks subscription

**_If prefix`contract` with `mark_`, the contract's mark price candlesticks will be subscribed; if prefix with `index_`, index price candlesticks will be subscribed._**

###  Request

  * channel

`futures.candlesticks`

  * event

`subscribe`

  * params

field | type | description  
---|---|---  
`interval` | String | Interval : "10s", "1m", "5m", "15m", "30m", "1h", "4h", "8h", "1d", "7d"  
`contract` | String | Futures contract name  

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.candlesticks","event": "subscribe", "payload" : ["1m", "BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.candlesticks","event": "subscribe", "payload" : ["1m", "BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.candlesticks","event":"subscribe","payload":["1m", "BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.candlesticks","event":"subscribe","payload":["1m", "BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545445847,
      "time_ms": 1545445847123,
      "channel": "futures.candlesticks",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Candlesticks notification

**Notify kline information of subscribed contract.**

###  Notify

  * channel

`futures.candlesticks`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`t` | Integer | Time  
`t_us` | Integer | Same as the `t` field, microsecond precision  
`o` | String | Open  
`c` | String | Close  
`h` | String | Highest  
`l` | String | Lowest  
`v` | String/Integer | Volume  
`n` | String | Futures contract name  
`a` | String | Amount  
`w` | Boolean | `true` means window close. `true` may be missing, but does not affect data usage  

    
    
    {
      "time": 1542162490,
      "time_ms": 1542162490123,
      "channel": "futures.candlesticks",
      "event": "update",
      "result": [
        {
          "t": 1545129300,
          "v": "27525555.5",
          "c": "95.4",
          "h": "96.9",
          "l": "89.5",
          "o": "94.3",
          "n": "1m_BTC_USDT",
          "a": "314732.87412",
          "w": false
        },
        {
          "t": 1545129300,
          "v": "27525556",
          "c": "95.4",
          "h": "96.9",
          "l": "89.5",
          "o": "94.3",
          "n": "1m_BTC_USDT",
          "a": "314732.87412",
          "w": true
        }
      ]
    }
    

Without `X-Gate-Size-Decimal: 1` header, `v` is integer:
    
    
    {
      "time": 1542162490,
      "time_ms": 1542162490123,
      "channel": "futures.candlesticks",
      "event": "update",
      "result": [
        {
          "t": 1545129300,
          "v": 27525555,
          "c": "95.4",
          "h": "96.9",
          "l": "89.5",
          "o": "94.3",
          "n": "1m_BTC_USDT",
          "a": "314732.87412",
          "w": false
        }
      ]
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.candlesticks`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "time": 1542162490,
      "time_ms": 1542162490123,
      "time_us": 1542162490123456,
      "channel": "futures.candlesticks",
      "event": "update",
      "result": [
        {
          "t": 1545129300,
          "t_us": 1545129300000000,
          "v": 27525555,
          "c": "95.4",
          "h": "96.9",
          "l": "89.5",
          "o": "94.3",
          "n": "1m_BTC_USDT",
          "a": "314732.87412",
          "w": false
        }
      ]
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.candlesticks`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "time": 1542162490,
      "time_ms": 1542162490123,
      "time_us": 1542162490123456,
      "channel": "futures.candlesticks",
      "event": "update",
      "result": [
        {
          "t": 1545129300,
          "t_us": 1545129300000000,
          "v": 27525555,
          "c": "95.4",
          "h": "96.9",
          "l": "89.5",
          "o": "94.3",
          "n": "1m_BTC_USDT",
          "a": "314732.87412",
          "w": false
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`specified contract kline information.`

Unsubscribe `specified contract kline information.`

###  Request

  * channel

`futures.candlesticks`

  * event

`unsubscribe`

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(
      '{"time" : 123456, "channel" : "futures.candlesticks", "event": "unsubscribe", "payload" : ["1m", "BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send(
      '{"time" : 123456, "channel" : "futures.candlesticks", "event": "unsubscribe", "payload" : ["1m", "BTC_USDT"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.candlesticks","event":"unsubscribe","payload":["1m", "BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	msg := `{"time":123456,"channel":"futures.candlesticks","event":"unsubscribe","payload":["1m", "BTC_USDT"]}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(msg))
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545445847,
      "time_ms": 1545445847123,
      "channel": "futures.candlesticks",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  public liquidates order API

**Provide a way to receive Gate liquidate order information. Liquidate orders of the same contract generated within one aggregation period (1 second by default) are aggregated and pushed in a batch as an array; when the number of buffered liquidate orders of a single contract reaches the limit (20 by default), they will be pushed immediately ahead of the period**

##  public liquidate order subscription

If you want to subscribe to liquidates order push in all contracts, use `!all` in the subscription request list

**public liquidates order notify**

###  request parameters

  * channel

`futures.public_liquidates`

  * event `subscribe`

  * params

name | type | required | describe  
---|---|---|---  
`contract` | String | Required | contract list  

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": 123456,
        "channel": "futures.public_liquidates",
        "event": "subscribe",
        "payload": ["BTC_USDT","BTC_USDT"],
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": 123456,
        "channel": "futures.public_liquidates",
        "event": "subscribe",
        "payload": ["BTC_USDT","BTC_USDT"],
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"encoding/json"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    123456,
    		"channel": "futures.public_liquidates",
    		"event":   "subscribe",
    		"payload": []string{"BTC_USDT", "BTC_USDT"},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"encoding/json"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    123456,
    		"channel": "futures.public_liquidates",
    		"event":   "subscribe",
    		"payload": []string{"BTC_USDT", "BTC_USDT"},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
        "time": 1545459681,
        "time_ms": 1545459681123,
        "channel": "futures.public_liquidates",
        "event": "subscribe",
        "result": {
        "status": "success"
        }
    }
    

##  public liquidate order notification

**Push public liquidate order updates**

###  Notify params

  * channel

`futures.public_liquidates`

  * event

`update`

  * params

name | type | describe  
---|---|---  
`result` | Array | all liquidate orders of the same contract within one aggregation period, may contain multiple records  
parameter | type | description  
---|---|---  
`price` | Float | order price  
`size` | string/Integer | liquidate order quantity  
`time` | Integer | liquidation time in milliseconds  
`time_us` | Integer | Same as the `time` field, microsecond precision  
`contract` | string | contract  

    
    
    {
        "channel": "futures.public_liquidates",
        "event": "update",
        "time": 1541505434,
        "time_ms": 1541505434123,
        "result": [
            {
            "price": "215.1",
            "size": "-124.5",
            "time": 1541486601123,
            "contract": "BTC_USDT"
            },
            {
            "price": "215.2",
            "size": "-10.5",
            "time": 1541486601456,
            "contract": "BTC_USDT"
            }
        ]
    }
    

Without `X-Gate-Size-Decimal: 1` header, `size` is integer:
    
    
    {
        "channel": "futures.public_liquidates",
        "event": "update",
        "time": 1541505434,
        "time_ms": 1541505434123,
        "result": [
            {
            "price": "215.1",
            "size": -124,
            "time": 1541486601123,
            "contract": "BTC_USDT"
            },
            {
            "price": "215.2",
            "size": -10,
            "time": 1541486601456,
            "contract": "BTC_USDT"
            }
        ]
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.public_liquidates`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.public_liquidates",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "time_us": 1541505434123456,
      "result": [
        {
          "price": "215.1",
          "size": -124,
          "time": 1541486601123,
          "time_us": 1541486601123000,
          "contract": "BTC_USDT"
        },
        {
          "price": "215.2",
          "size": -10,
          "time": 1541486601456,
          "time_us": 1541486601456000,
          "contract": "BTC_USDT"
        }
      ]
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.public_liquidates`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.public_liquidates",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "time_us": 1541505434123456,
      "result": [
        {
          "price": "215.1",
          "size": -124,
          "time": 1541486601123,
          "time_us": 1541486601123000,
          "contract": "BTC_USDT"
        },
        {
          "price": "215.2",
          "size": -10,
          "time": 1541486601456,
          "time_us": 1541486601456000,
          "contract": "BTC_USDT"
        }
      ]
    }
    

##  Cancel subscription

**public liquidate order Unsubscribe**

###  params

  * channel

`futures.public_liquidates`

  * event

`unsubscribe`

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": 123456,
        "channel": "futures.public_liquidates",
        "event": "unsubscribe",
        "payload": ["BTC_USDT"],
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": 123456,
        "channel": "futures.public_liquidates",
        "event": "unsubscribe",
        "payload": ["BTC_USDT"],
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"encoding/json"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    123456,
    		"channel": "futures.public_liquidates",
    		"event":   "unsubscribe",
    		"payload": []string{"BTC_USDT"},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"encoding/json"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    123456,
    		"channel": "futures.public_liquidates",
    		"event":   "unsubscribe",
    		"payload": []string{"BTC_USDT"},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns the JSON structure as follows：
    
    
    {
        "time": 1545459681,
        "time_ms": 1545459681123,
        "channel": "futures.public_liquidates",
        "event": "unsubscribe",
        "result": {
        "status": "success"
        }
    }
    

#  Contract Info API

**The contract_info channel allows you to receive updates of contract precision information (quanto multiplier, order price precision, mark price precision) and risk limit tiers**

##  Contract info subscription

Subscribe`to contract info push`

If you want to subscribe to contract info push in all contracts, use `!all` in the subscription request list

Subscribe `to contract info push`

###  request parameters

  * channel

`futures.contract_info`

  * event `subscribe`

  * params

name | type | required | describe  
---|---|---|---  
`contract` | String | Required | contract list  

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": 123456,
        "channel": "futures.contract_info",
        "event": "subscribe",
        "payload": ["BTC_USDT"],
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": 123456,
        "channel": "futures.contract_info",
        "event": "subscribe",
        "payload": ["BTC_USDT"],
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"encoding/json"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, nil)
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    123456,
    		"channel": "futures.contract_info",
    		"event":   "subscribe",
    		"payload": []string{"BTC_USDT"},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"encoding/json"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    123456,
    		"channel": "futures.contract_info",
    		"event":   "subscribe",
    		"payload": []string{"BTC_USDT"},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
        "time": 1545459681,
        "time_ms": 1545459681123,
        "channel": "futures.contract_info",
        "event": "subscribe",
        "result": {
        "status": "success"
        }
    }
    

##  Contract info notification

After a successful subscription, if the server already has a cached snapshot of the contract, a full message with `event` set to `all` will be pushed immediately. Afterwards, when the contract precision information or risk limit tiers change, a message with `event` set to `update` will be pushed. When only precision information changes, the `update` message may not carry the `risk_limit_tiers` field.

**Push contract info updates**

###  Notify params

  * channel

`futures.contract_info`

  * event

`all` / `update`

  * params

name | type | describe  
---|---|---  
`result` | Object | contract info object. When event is `all` it is the current snapshot; when `update`, the latest info  
name | type | description  
---|---|---  
`contract` | String | contract name  
`quanto_multiplier` | String | quanto multiplier  
`order_price_round` | String | order price precision  
`mark_price_round` | String | mark price precision  
`risk_limit_tiers` | Array | risk limit tier list, may be absent when only precision changes  
  
`risk_limit_tiers` fields:

name | type | description  
---|---|---  
`tier` | Integer | tier level  
`risk_limit` | String | risk limit  
`initial_rate` | String | initial margin rate  
`maintenance_rate` | String | maintenance margin rate  
`leverage_max` | String | maximum leverage  
`contract` | String | contract name  
`deduction` | String | maintenance margin deduction  

First push after subscription (event=all):
    
    
    {
        "channel": "futures.contract_info",
        "event": "all",
        "time": 1541505434,
        "time_ms": 1541505434123,
        "result": {
            "contract": "BTC_USDT",
            "quanto_multiplier": "0.0001",
            "order_price_round": "0.1",
            "mark_price_round": "0.01",
            "risk_limit_tiers": [
                {
                    "tier": 1,
                    "risk_limit": "1000000",
                    "initial_rate": "0.01",
                    "maintenance_rate": "0.005",
                    "leverage_max": "100",
                    "contract": "BTC_USDT",
                    "deduction": "0"
                }
            ]
        }
    }
    

Contract info update push (event=update):
    
    
    {
        "channel": "futures.contract_info",
        "event": "update",
        "time": 1541505434,
        "time_ms": 1541505434123,
        "result": {
            "contract": "BTC_USDT",
            "quanto_multiplier": "0.0001",
            "order_price_round": "0.5",
            "mark_price_round": "0.01"
        }
    }
    

##  Cancel subscription

Unsubscribe`contract info updates`

Unsubscribe `contract info updates`

###  params

  * channel

`futures.contract_info`

  * event

`unsubscribe`

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": 123456,
        "channel": "futures.contract_info",
        "event": "unsubscribe",
        "payload": ["BTC_USDT"],
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": 123456,
        "channel": "futures.contract_info",
        "event": "unsubscribe",
        "payload": ["BTC_USDT"],
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"encoding/json"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, nil)
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    123456,
    		"channel": "futures.contract_info",
    		"event":   "unsubscribe",
    		"payload": []string{"BTC_USDT"},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    	"encoding/json"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial(url, http.Header{"timeUnit": []string{"microsecond"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    123456,
    		"channel": "futures.contract_info",
    		"event":   "unsubscribe",
    		"payload": []string{"BTC_USDT"},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write message error:", err)
    	}
    
    	_, message, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read message error:", err)
    	}
    
    	fmt.Println(string(message))
    }
    
    

The above command returns the JSON structure as follows：
    
    
    {
        "time": 1545459681,
        "time_ms": 1545459681123,
        "channel": "futures.contract_info",
        "event": "unsubscribe",
        "result": {
        "status": "success"
        }
    }
    

#  Contract Stats API

**The contract_stats channel allows you to obtain contract statistics.**

##  Contract Stats subscription

Subscribe`futures contract stats.`

Subscribe `futures contract stats.`

###  Request

  * channel

`futures.contract_stats`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`contract` | String | Yes | Futures contract name  
`interval` | String | Yes | Interval : "1m", "5m", "15m", "30m", "1h", "4h", "8h", "1d", "3d", "7d"  

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send('{"time" : 123456, "channel" : "futures.contract_stats","event": "subscribe", "payload" : ["BTC_USDT","1m"]}')
    print(ws.recv())
    

Code example
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send('{"time" : 123456, "channel" : "futures.contract_stats","event": "subscribe", "payload" : ["BTC_USDT","1m"]}')
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	message := `{
    		"time": 123456,
    		"channel": "futures.contract_stats",
    		"event": "subscribe",
    		"payload": ["BTC_USDT", "1m"]
    	}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(message))
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(msg))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	message := `{
    		"time": 123456,
    		"channel": "futures.contract_stats",
    		"event": "subscribe",
    		"payload": ["BTC_USDT", "1m"]
    	}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(message))
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(msg))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545404023,
      "time_ms": 1545404023123,
      "channel": "futures.contract_stats",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Contract Stats notification

**Notify subscribed contract stats.**

###  Notify

  * channel

`futures.contract_stats`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`time` | Integer | Stat timestamp  
`time_us` | Integer | Same as the `time` field, microsecond precision  
`contract` | String | Contract Name  
`mark_price` | Float | Current mark price  
`lsr_taker` | Float | Long/short account number ratio  
`lsr_account` | Float | Long/short taker size ratio  
`long_liq_size` | String/Integer | Long liquidation size  
`long_liq_amount` | Float | Long liquidation amount(base currency)  
`long_liq_usd` | Float | Long liquidation volume(quote currency)  
`short_liq_size` | String/Integer | Short liquidation size  
`short_liq_amount` | Float | Short liquidation amount(base currency)  
`short_liq_usd` | Float | Short liquidation volume(quote currency)  
`open_interest` | String/Integer | Open interest size  
`open_interest_usd` | Float | Open interest volume(quote currency)  
`top_lsr_account` | Float | Top trader long/short account ratio  
`top_lsr_size` | Float | Top trader long/short position ratio  

    
    
    {
      "time": 1541659086,
      "time_ms": 1541659086123,
      "channel": "futures.contract_stats",
      "event": "update",
      "result": [
        {
          "time": 1603865400,
          "contract": "BTC_USDT",
          "lsr_taker": 100,
          "lsr_account": 0.5,
          "long_liq_size": "0",
          "short_liq_size": "0",
          "open_interest": "124724",
          "short_liq_usd": 0,
          "mark_price": "8865",
          "top_lsr_size": 1.02,
          "short_liq_amount": 0,
          "long_liq_amount": 0,
          "open_interest_usd": 1511,
          "top_lsr_account": 1.5,
          "long_liq_usd": 0
        }
      ]
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.contract_stats`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "time": 1541659086,
      "time_ms": 1541659086123,
      "time_us": 1541659086123456,
      "channel": "futures.contract_stats",
      "event": "update",
      "result": [
        {
          "time": 1603865400,
          "time_us": 1603865400000000,
          "contract": "BTC_USDT",
          "lsr_taker": 100,
          "lsr_account": 0.5,
          "long_liq_size": "0",
          "short_liq_size": "0",
          "open_interest": "124724",
          "short_liq_usd": 0,
          "mark_price": "8865",
          "top_lsr_size": 1.02,
          "short_liq_amount": 0,
          "long_liq_amount": 0,
          "open_interest_usd": 1511,
          "top_lsr_account": 1.5,
          "long_liq_usd": 0
        }
      ]
    }
    

With the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.contract_stats`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "time": 1541659086,
      "time_ms": 1541659086123,
      "time_us": 1541659086123456,
      "channel": "futures.contract_stats",
      "event": "update",
      "result": [
        {
          "time": 1603865400,
          "time_us": 1603865400000000,
          "contract": "BTC_USDT",
          "lsr_taker": 100,
          "lsr_account": 0.5,
          "long_liq_size": "0",
          "short_liq_size": "0",
          "open_interest": "124724",
          "short_liq_usd": 0,
          "mark_price": "8865",
          "top_lsr_size": 1.02,
          "short_liq_amount": 0,
          "long_liq_amount": 0,
          "open_interest_usd": 1511,
          "top_lsr_account": 1.5,
          "long_liq_usd": 0
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`contract stats.`

Unsubscribe `contract stats.`

###  Request

  * channel

`futures.contract_stats`

  * event

`unsubscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`contract` | String | Yes | Futures contract name  
`interval` | String | Yes | Interval : "1m", "5m", "15m", "30m", "1h", "4h", "8h", "1d", "7d"  

**Note:`contract` is `unsub_all`, which means cancel all**

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": 123456,
        "channel": "futures.contract_stats",
        "event": "unsubscribe",
        "payload": ["BTC_USDT","1m"]
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": 123456,
        "channel": "futures.contract_stats",
        "event": "unsubscribe",
        "payload": ["BTC_USDT","1m"]
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := `{
    		"time": 123456,
    		"channel": "futures.contract_stats",
    		"event": "unsubscribe",
    		"payload": ["BTC_USDT", "1m"]
    	}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(req))
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(msg))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := `{
    		"time": 123456,
    		"channel": "futures.contract_stats",
    		"event": "unsubscribe",
    		"payload": ["BTC_USDT", "1m"]
    	}`
    
    	err = conn.WriteMessage(websocket.TextMessage, []byte(req))
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(msg))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545404900,
      "time_ms": 1545404900123,
      "channel": "futures.contract_stats",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  ADL Risk Warning API

**The public`futures.adl_warning` channel provides market-level ADL risk warning updates.**

This channel does not require authentication and supports JSON connections only.

Market-level auto-deleveraging (ADL) risk warnings help users understand changes in the risk of ADL occurring in a contract market. The platform determines the risk state based on the insurance fund's positions in that market and the corresponding market limits. Only the resulting state is provided; the underlying thresholds and calculation formulas are not disclosed.

Users receive notifications only after establishing a WebSocket connection and subscribing to the relevant channel or contracts. Users who have not subscribed or have disconnected do not receive notifications.

###  Status description

Status descriptionStatus | Description  
---|---  
`normal` | The probability of ADL occurring in this market is low. However, sudden, significant market volatility may generate a large volume of liquidation orders and trigger ADL.  
`warning` | The probability of ADL occurring in this market is high. The insurance fund has limited remaining capacity to absorb liquidation orders, and new liquidations in this market are likely to be handled through ADL.  
`adl_risk` | The market is in a state where the insurance fund can no longer absorb liquidation orders. Any new liquidations must therefore be handled through ADL. This status does not, by itself, indicate that ADL has already occurred.  
  
###  Additional notes

  1. `normal`, `warning`, and `adl_risk` are market-level risk states. They do not determine whether an individual user's position will or will not be subject to ADL.
  2. `adl_risk` does not mean that ADL has already occurred, nor does it mean that all users will be affected.
  3. These states are provided solely to help users understand changes in market risk and do not constitute trading advice.
  4. Users are solely responsible for the trading outcomes of any actions taken based on these states, including reducing or increasing positions, canceling orders, or adjusting trading strategies.
  5. To query historical liquidation orders, refer to [Query Liquidation Order History ](https://www.gate.com/docs/developers/apiv4/en/futures/#query-liquidation-order-history).

##  ADL risk warning subscription

###  Request

  * channel

`futures.adl_warning`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`contract` | String | Yes | Contract name. Multiple contracts can be provided, or use `!all` as the only value to subscribe to all contracts  

The payload must not be empty. `!all` cannot be combined with a contract name, and every specified contract must exist for the settlement currency of the connection. Repeated contract names are ignored.

If a matching contract is already in `warning` or `adl_risk`, its initial `event=all` snapshot is sent before the subscription response.

Subscribe to one or more contracts:
    
    
    {
      "time": 1781234567,
      "channel": "futures.adl_warning",
      "event": "subscribe",
      "payload": ["BTC_USDT", "ETH_USDT"]
    }
    

Subscribe to all contracts for the settlement currency of the connection:
    
    
    {
      "time": 1781234567,
      "channel": "futures.adl_warning",
      "event": "subscribe",
      "payload": ["!all"]
    }
    

If all matching contracts are currently `normal`, the server returns only the subscription response:
    
    
    {
      "time": 1781234567,
      "time_ms": 1781234567123,
      "channel": "futures.adl_warning",
      "event": "subscribe",
      "payload": ["BTC_USDT", "ETH_USDT"],
      "result": {
        "status": "success"
      }
    }
    

##  ADL risk warning notification

###  Notify

  * channel

`futures.adl_warning`

  * event

`all` for the initial risk snapshot, or `update` for subsequent notifications

  * params

field | type | description  
---|---|---  
`contract` | String | Contract name  
`settle` | String | Settlement currency in lowercase, such as `btc`, `usdt`, or `usd1`  
`state` | String | Market-level ADL risk state: `normal`, `warning`, or `adl_risk`. See Status description  
`update_time` | Integer | Time when the risk state was calculated, in Unix milliseconds  

`warning` and `adl_risk` states are pushed once per second while they remain active. A transition back to `normal` is pushed once and is not repeated. Contracts that are `normal` when first subscribed do not produce an initial snapshot.

Initial risk snapshot after subscription:
    
    
    {
      "time": 1781234567,
      "time_ms": 1781234567123,
      "channel": "futures.adl_warning",
      "event": "all",
      "result": {
        "contract": "BTC_USDT",
        "settle": "usdt",
        "state": "warning",
        "update_time": 1781234567000
      }
    }
    

Risk update:
    
    
    {
      "time": 1781234568,
      "time_ms": 1781234568123,
      "channel": "futures.adl_warning",
      "event": "update",
      "result": {
        "contract": "BTC_USDT",
        "settle": "usdt",
        "state": "adl_risk",
        "update_time": 1781234567000
      }
    }
    

Recovery update:
    
    
    {
      "time": 1781234578,
      "time_ms": 1781234578123,
      "channel": "futures.adl_warning",
      "event": "update",
      "result": {
        "contract": "BTC_USDT",
        "settle": "usdt",
        "state": "normal",
        "update_time": 1781234577000
      }
    }
    

##  Cancel ADL risk warning subscription

###  Request

  * channel

`futures.adl_warning`

  * event

`unsubscribe`

  * params

Use the same payload rules as subscription. Use `["!all"]` to cancel an all-contract subscription.

    
    
    {
      "time": 1781234579,
      "channel": "futures.adl_warning",
      "event": "unsubscribe",
      "payload": ["BTC_USDT", "ETH_USDT"]
    }
    

The server returns:
    
    
    {
      "time": 1781234579,
      "time_ms": 1781234579123,
      "channel": "futures.adl_warning",
      "event": "unsubscribe",
      "payload": ["BTC_USDT", "ETH_USDT"],
      "result": {
        "status": "success"
      }
    }
    

#  Orders API

**Provides a way to receive user closed orders.**

WARNING

Authentication required.

##  Orders subscription

Subscribe`user orders update`

If you want to subscribe to order updates in all contracts, use `!all` in contract list.

Subscribe `user orders update`

###  Request

  * channel

`futures.orders`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`user id` | String | yes | User id  
`contract` | String | yes | Futures contract name  

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": int(time.time()),
      "channel": "futures.orders",
      "event": "subscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": int(time.time()),
      "channel": "futures.orders",
      "event": "subscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.orders",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.orders",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.orders",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Orders notification

**Notify user orders information when an order is put, updated or finished.**

###  Notify

  * channel

`futures.orders`

  * event

`update`

  * params

`For the meaning of parameters, please refer to http interface.`

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`create_time` | Integer | Creation time of order(deprecated)  
`create_time_ms` | Integer | Creation timestamp in milliseconds of order  
`create_time_us` | Integer | Same as the `create_time` field, microsecond precision  
`fill_price` | String | Fill price of the order  
`finish_as` | String | How the order was finished:  
  
\- filled: all filled  
\- cancelled: manually cancelled  
\- liquidated: cancelled because of liquidation  
\- ioc: time in force is `IOC`, finish immediately  
\- auto_deleveraged: finished by ADL  
\- reduce_only: cancelled because of increasing position while `reduce-only` set  
\- position_closed: cancelled because the position was closed  
\- reduce_out: only reduce positions by excluding hard-to-fill orders  
\- stp: cancelled because self trade prevention  
`iceberg` | String/Integer | Display size for iceberg order. 0 for non-iceberg. Note that you will have to pay the taker fee for the hidden size  
`id` | Integer | Futures order ID  
`is_close` | Bool | Is the order to close position  
`is_liq` | Bool | Is the order for liquidation  
`left` | String/Integer | Size left to be traded  
`mkfr` | Float | Maker fee  
`is_reduce_only` | Bool | Is the order reduce-only  
`status` | String | Order status  
\- open: waiting to be traded  
\- finished: finished  
`tkfr` | Float | Taker fee  
`price` | String | Order price. 0 for market order with tif set as ioc  
`refu` | Integer | Reference user ID  
`refr` | Float |   
`size` | String/Integer | Order size. Specify positive number to make a bid, and negative number to ask  
`text` | String | User defined information.  
`tif` | String | Time in force  
\- gtc: GoodTillCancelled   
\- ioc: ImmediateOrCancelled, taker only  
\- poc: PendingOrCancelled, makes a post-only order that always enjoys a maker fee  
\- fok: FillOrKill, fill either completely or none  
Only ioc and fok are supported when type=market  
`finish_time` | Integer | Order finished unix timestamp in seconds. For unfinished orders, this field returns a value of 0.  
`finish_time_ms` | Integer | Order finished unix timestamp in milliseconds. For unfinished orders, this field returns a value of 0.  
`finish_time_us` | Integer | Same as the `finish_time` field, microsecond precision  
`user` | String | User ID  
`contract` | String | Futures contract  
`stp_id` | String | Orders between users in the same stp_id group are not allowed to be self-traded  
1\. If the stp_id of two orders being matched is non-zero and equal, they will not be executed. Instead, the corresponding strategy will be executed based on the stp_act of the taker.  
2\. stp_id returns 0 by default for orders that have not been set for STP group  
`stp_act` | String | Self-Trading Prevention Action. Users can use this field to set self-trade prevetion strategies  
1\. After users join the STP Group, he can pass stp_act to limit the user's self-trade prevetion strategy. If stp_act is not passed, the default is cn strategy。  
2\. When the user does not join the STP group, an error will be returned when passing the stp_act parameter。  
3\. If the user did not use 'stp_act' when placing the order, 'stp_act' will return '-'  
\- cn: Cancel newest, Cancel new orders and keep old ones  
\- co: Cancel oldest, Cancel old orders and keep new ones  
\- cb: Cancel both, Both old and new orders will be cancelled  
`amend_text` | String | The custom data that the user remarked when amending the order  
`update_id` | Integer | Update ID  
`update_time` | Integer | Update Time (Milliseconds Timestamp)  
`update_time_us` | Integer | Same as the `update_time` field, microsecond precision  
`biz_info` | String | Users can annotate this modification with information.  
`stop_profit_price` | String | Stop Profit Price  
`stop_loss_price` | String | Stop Loss Price  
`market_order_slip_ratio` | String | The preset maximum slippage ratio (not representing actual slippage) for this market order is 0.03 representing the maximum slippage of 3%  
`id_string` | String | Order ID as string  
`is_voucher` | Bool | Whether this is a voucher order  
`role` | String | Trade role  
`fee` | Float | Fee  
`point_fee` | Float | Point fee  
`bbo` | String | BBO order option  
`pos_margin_mode` | String | Position margin mode  
`leverage` | String | Leverage (string)  
`stop_profit` | Object | Take-profit extension (`tp`/`op`/`type`)  
`stop_loss` | Object | Stop-loss extension (`tp`/`op`/`type`)  

    
    
    {
      "channel": "futures.orders",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "result": [
        {
          "contract": "BTC_USDT",
          "create_time": 1628736847,
          "create_time_ms": 1628736847325,
          "fill_price": "40000.4",
          "finish_as": "filled",
          "finish_time": 1628736848,
          "finish_time_ms": 1628736848321,
          "iceberg": "0",
          "id": 4872460,
          "id_string": "4872460",
          "is_close": false,
          "is_liq": false,
          "is_reduce_only": false,
          "is_voucher": false,
          "left": "0",
          "mkfr": -0.00025,
          "price": "40000.4",
          "refr": 0,
          "refu": 0,
          "size": "1.5",
          "status": "finished",
          "text": "api",
          "tif": "gtc",
          "tkfr": 0.0005,
          "user": "110xxxxx",
          "update_id": 1,
          "update_time": 1541505434123,
          "biz_info": "-",
          "stp_act": "-",
          "stp_id": "0",
          "amend_text": "-",
          "role": "taker",
          "fee": 0.0009290592,
          "point_fee": 0,
          "bbo": "-",
          "pos_margin_mode": "cross",
          "leverage": "10",
          "stop_loss_price": "",
          "stop_profit_price": "",
          "market_order_slip_ratio": "0.03"
        }
      ]
    }
    

Without `X-Gate-Size-Decimal: 1` header, `size`, `left`, and `iceberg` are integers:
    
    
    {
      "channel": "futures.orders",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "result": [
        {
          "contract": "BTC_USDT",
          "create_time": 1628736847,
          "create_time_ms": 1628736847325,
          "fill_price": "40000.4",
          "finish_as": "filled",
          "finish_time": 1628736848,
          "finish_time_ms": 1628736848321,
          "iceberg": 0,
          "id": 4872460,
          "id_string": "4872460",
          "is_close": false,
          "is_liq": false,
          "is_reduce_only": false,
          "left": 0,
          "mkfr": -0.00025,
          "price": "40000.4",
          "size": 1,
          "status": "finished",
          "text": "api",
          "tif": "gtc",
          "tkfr": 0.0005,
          "user": "110xxxxx",
          "update_id": 1,
          "update_time": 1541505434123,
          "market_order_slip_ratio": "0.03"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.orders`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.orders",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "time_us": 1541505434123456,
      "result": [
        {
          "contract": "BTC_USDT",
          "create_time": 1628736847,
          "create_time_ms": 1628736847325,
          "create_time_us": 1628736847325000,
          "fill_price": "40000.4",
          "finish_as": "filled",
          "finish_time": 1628736848,
          "finish_time_ms": 1628736848321,
          "finish_time_us": 1628736848321000,
          "iceberg": 0,
          "id": 4872460,
          "id_string": "4872460",
          "is_close": false,
          "is_liq": false,
          "is_reduce_only": false,
          "left": 0,
          "mkfr": -0.00025,
          "price": "40000.4",
          "size": 1,
          "status": "finished",
          "text": "api",
          "tif": "gtc",
          "tkfr": 0.0005,
          "user": "110xxxxx",
          "update_id": 1,
          "update_time": 1541505434123,
          "update_time_us": 1541505434123000,
          "market_order_slip_ratio": "0.03"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.orders`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.orders",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "time_us": 1541505434123456,
      "result": [
        {
          "contract": "BTC_USDT",
          "create_time": 1628736847,
          "create_time_ms": 1628736847325,
          "create_time_us": 1628736847325000,
          "fill_price": "40000.4",
          "finish_as": "filled",
          "finish_time": 1628736848,
          "finish_time_ms": 1628736848321,
          "finish_time_us": 1628736848321000,
          "iceberg": 0,
          "id": 4872460,
          "id_string": "4872460",
          "is_close": false,
          "is_liq": false,
          "is_reduce_only": false,
          "left": 0,
          "mkfr": -0.00025,
          "price": "40000.4",
          "size": 1,
          "status": "finished",
          "text": "api",
          "tif": "gtc",
          "tkfr": 0.0005,
          "user": "110xxxxx",
          "update_id": 1,
          "update_time": 1541505434123,
          "update_time_us": 1541505434123000,
          "market_order_slip_ratio": "0.03"
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`user orders update notification, for all contract.`

Unsubscribe `user orders update notification, for all contract.`

###  Request

  * channel

`futures.orders`

  * event

`unsubscribe`

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": int(time.time()),
      "channel": "futures.orders",
      "event": "unsubscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": int(time.time()),
      "channel": "futures.orders",
      "event": "unsubscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.orders",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx", // replace with your API key
    			"SIGN":   "xxxx", // replace with your generated signature
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.orders",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx", // replace with your API key
    			"SIGN":   "xxxx", // replace with your generated signature
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.orders",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Orders V2 API

**Supported environments: USDT futures live trading and TestNet.**

  * Real Trading: `wss://fx-ws.gateio.ws/v4/ws/usdt`
  * TestNet: `wss://ws-testnet.gate.com/v4/ws/futures/usdt`

`futures.orders_v2` provides real-time order creation, fill, amendment, and cancellation updates from the matching stage, before clearing. It is available only for UTA3.0 users on the USDT-settled futures API WebSocket endpoint, using JSON encoding. PB and SBE subscriptions are not supported.

Authentication is required. The authenticated user determines which orders are pushed. The service checks that user's UTA3.0 eligibility; a user ID supplied in `payload` cannot select another account.

This channel excludes liquidation orders and clearing information. It retains `mkfr` as a fee rate and omits `fee`, `point_fee`, `role`, `refu`, `refr`, `tkfr`, and `update_time`. Use `update_time_ms` for the ME timestamp.

`futures.orders` and `futures.orders_v2` can be subscribed independently on the same connection. Do not infer event ordering from which channel's message arrives first. After migrating an account to UTA3.0, subscribe again to use this channel.

##  Orders V2 subscription

Use `channel: "futures.orders_v2"` and `event: "subscribe"`. Generate the signature using this channel name, event, and request time as described in Authentication.

Payload format:

Field | Type | Required | Description  
---|---|---|---  
`payload` | Array[String] | Yes | Contract list, optionally preceded by the user ID. Examples: `["BTC_USDT"]`, `["20011", "BTC_USDT", "ETH_USDT"]`, or `["!all"]`.  
  
A contract entry may also contain comma-separated names, such as `"BTC_USDT,ETH_USDT"`. Use `!all` to subscribe to all contracts. Repeated subscriptions add contracts; duplicate contracts and overlap with `!all` do not cause duplicate pushes. The entire payload is validated before subscriptions change; an invalid contract rejects the whole request.

A successful subscription returns an acknowledgement only, with no historical order snapshot. The first message after subscribing may be an update to an existing order. Events missed during a disconnected period are not replayed.

Subscription errors:

Code | Description  
---|---  
`2` | Invalid user ID or contract, non-UTA3.0 account, or unsupported PB/SBE encoding.  
`3` | The service cannot query the account eligibility.  
`4` | Authentication is required or has failed.  
      
    
    {
      "time": 1628736847,
      "channel": "futures.orders_v2",
      "event": "subscribe",
      "payload": [
        "BTC_USDT"
      ],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    
    
    
    {
      "time": 1628736847,
      "time_ms": 1628736847320,
      "channel": "futures.orders_v2",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Orders V2 notification

All order events use `event: "update"`. `result` is an array of order objects.

`size`, `left`, `iceberg`, `price`, and `fill_price` are always decimal strings, with fractional quantities preserved. This is the same with or without the `X-Gate-Size-Decimal: 1` header.

`create_time_ms` comes from OMS. For an order creation event, `update_time_ms` is when the order reaches ME; for later fills, amendments, or cancellations, it is the ME update time. “Creation event” does not mean the first message on a newly subscribed connection. A later event's `update_time_ms - create_time_ms` includes the order's lifetime and does not measure that amendment's or cancellation's OMS-to-ME latency.

The outer `time` and `time_ms` are WS envelope timestamps in seconds and milliseconds. `finish_time` and `finish_time_ms` follow the upstream event log timestamp. These fields must not substitute for the ME `update_time_ms`. Messages without valid positive OMS/ME millisecond timestamps are not pushed; the service does not fill them using local time.

Order fields:

Field | Type | Description  
---|---|---  
`contract` | String | Futures contract name.  
`create_time` | Integer | OMS order creation timestamp in seconds.  
`create_time_ms` | Integer | OMS order creation timestamp in milliseconds.  
`create_time_us` | Integer | Same as the `create_time` field, microsecond precision  
`fill_price` | String | Order fill price, as a decimal string.  
`finish_as` | String | `_new` for creation and `_update` for updates while the order is open. For a finished order, the completion reason, such as `filled`, `cancelled`, `ioc`, `poc`, `fok`, or `stp`; other reasons follow `futures.orders`.  
`finish_time` | Integer | Upstream order event log timestamp in seconds; this is not a clearing completion timestamp.  
`finish_time_ms` | Integer | Upstream order event log timestamp in milliseconds; this is not the ME update timestamp.  
`finish_time_us` | Integer | Same as the `finish_time` field, microsecond precision  
`iceberg` | String | Displayed iceberg order size, as a decimal string. `"0"` for a regular order.  
`id` | Integer | Order ID. Use `id_string` if your client cannot preserve large integers.  
`id_string` | String | Order ID as a string.  
`is_close` | Boolean | Whether the order closes a position.  
`is_liq` | Boolean | Always `false` on this channel; liquidation orders are excluded.  
`is_reduce_only` | Boolean | Whether the order is reduce-only.  
`is_voucher` | Boolean | Whether this is a voucher order.  
`left` | String | Remaining order size, as a decimal string.  
`mkfr` | Float | Maker fee rate; this is not a settled fee amount.  
`price` | String | Order price, as a decimal string. `"0"` for a market order.  
`size` | String | Order size, as a decimal string; positive for buy and negative for sell.  
`status` | String | Order status: `open` (waiting to trade) or `finished`.  
`text` | String | User-defined order information.  
`tif` | String | Time in force: `gtc` (good till cancelled), `ioc` (immediate or cancel), `poc` (post only), or `fok` (fill or kill).  
`user` | String | User ID.  
`update_id` | Integer | Order update ID.  
`update_time_ms` | Integer | ME timestamp in milliseconds. For creation, when the order reaches ME; for a fill, amendment, or cancellation, when ME updates the order.  
`update_time_us` | Integer | Same as the `update_time` field, microsecond precision  
`biz_info` | String | Business information attached to the order update.  
`stp_act` | String | Self-trade prevention action: `cn` (cancel newest), `co` (cancel oldest), `cb` (cancel both), or `-` if unset.  
`stp_id` | String | Self-trade prevention group ID; `"0"` if unset.  
`amend_text` | String | User-defined information attached to an amendment.  
`bbo` | String | BBO order option; `-` if unset.  
`pos_margin_mode` | String | Position margin mode: `cross` or `isolated`.  
`leverage` | String | Leverage, or an empty string if not supplied.  
`stop_loss_price` | String | Stop-loss price, or an empty string if unset.  
`stop_profit_price` | String | Take-profit price, or an empty string if unset.  
`market_order_slip_ratio` | String | Preset maximum slippage ratio for a market order. `"0.03"` means 3%; this is not actual slippage.  
      
    
    {
      "channel": "futures.orders_v2",
      "event": "update",
      "time": 1628736848,
      "time_ms": 1628736848325,
      "result": [
        {
          "contract": "BTC_USDT",
          "create_time": 1628736847,
          "create_time_ms": 1628736847325,
          "fill_price": "40000.4",
          "finish_as": "filled",
          "finish_time": 1628736848,
          "finish_time_ms": 1628736848321,
          "iceberg": "0",
          "id": 4872460,
          "id_string": "4872460",
          "is_close": false,
          "is_liq": false,
          "is_reduce_only": false,
          "is_voucher": false,
          "left": "0",
          "mkfr": -0.00025,
          "price": "40000.4",
          "size": "1.5",
          "status": "finished",
          "text": "api",
          "tif": "gtc",
          "user": "20011",
          "update_id": 1,
          "update_time_ms": 1628736848320,
          "biz_info": "-",
          "stp_act": "-",
          "stp_id": "0",
          "amend_text": "-",
          "bbo": "-",
          "pos_margin_mode": "cross",
          "leverage": "10",
          "stop_loss_price": "",
          "stop_profit_price": "",
          "market_order_slip_ratio": "0.03"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.orders_v2`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.orders_v2",
      "event": "update",
      "time": 1628736848,
      "time_ms": 1628736848325,
      "time_us": 1628736848325456,
      "result": [
        {
          "contract": "BTC_USDT",
          "create_time": 1628736847,
          "create_time_ms": 1628736847325,
          "create_time_us": 1628736847325000,
          "fill_price": "40000.4",
          "finish_as": "filled",
          "finish_time": 1628736848,
          "finish_time_ms": 1628736848321,
          "finish_time_us": 1628736848321000,
          "iceberg": "0",
          "id": 4872460,
          "id_string": "4872460",
          "is_close": false,
          "is_liq": false,
          "is_reduce_only": false,
          "is_voucher": false,
          "left": "0",
          "mkfr": -0.00025,
          "price": "40000.4",
          "size": "1.5",
          "status": "finished",
          "text": "api",
          "tif": "gtc",
          "user": "20011",
          "update_id": 1,
          "update_time_ms": 1628736848320,
          "update_time_us": 1628736848320000,
          "biz_info": "-",
          "stp_act": "-",
          "stp_id": "0",
          "amend_text": "-",
          "bbo": "-",
          "pos_margin_mode": "cross",
          "leverage": "10",
          "stop_loss_price": "",
          "stop_profit_price": "",
          "market_order_slip_ratio": "0.03"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.orders_v2`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.orders_v2",
      "event": "update",
      "time": 1628736848,
      "time_ms": 1628736848325,
      "time_us": 1628736848325456,
      "result": [
        {
          "contract": "BTC_USDT",
          "create_time": 1628736847,
          "create_time_ms": 1628736847325,
          "create_time_us": 1628736847325000,
          "fill_price": "40000.4",
          "finish_as": "filled",
          "finish_time": 1628736848,
          "finish_time_ms": 1628736848321,
          "finish_time_us": 1628736848321000,
          "iceberg": "0",
          "id": 4872460,
          "id_string": "4872460",
          "is_close": false,
          "is_liq": false,
          "is_reduce_only": false,
          "is_voucher": false,
          "left": "0",
          "mkfr": -0.00025,
          "price": "40000.4",
          "size": "1.5",
          "status": "finished",
          "text": "api",
          "tif": "gtc",
          "user": "20011",
          "update_id": 1,
          "update_time_ms": 1628736848320,
          "update_time_us": 1628736848320000,
          "biz_info": "-",
          "stp_act": "-",
          "stp_id": "0",
          "amend_text": "-",
          "bbo": "-",
          "pos_margin_mode": "cross",
          "leverage": "10",
          "stop_loss_price": "",
          "stop_profit_price": "",
          "market_order_slip_ratio": "0.03"
        }
      ]
    }
    

##  Orders V2 cancellation of subscription

Use `event: "unsubscribe"` with the same payload rules. `payload: ["!all"]` clears all subscriptions to `futures.orders_v2` on this connection. Removing subscriptions does not require a new UTA3.0 eligibility query.

A contract currently subscribed on this connection can still be unsubscribed after delisting; if a request includes an unknown contract that is not subscribed on this connection, the entire request is rejected and existing subscriptions are kept.
    
    
    {
      "time": 1628736849,
      "channel": "futures.orders_v2",
      "event": "unsubscribe",
      "payload": [
        "!all"
      ],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    
    
    
    {
      "time": 1628736849,
      "time_ms": 1628736849123,
      "channel": "futures.orders_v2",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  User trades API

**Provides a way to receive user trades.**

WARNING

Authentication required.

##  User trades subscription

Subscribe`for user trades update.`

If you want to subscribe to user trade updates in all contracts, use `!all` in contract list.

Subscribe `for user trades update.`

###  Request

  * channel

`futures.usertrades`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`user id` | String | yes | User id  
`contract` | String | yes | Futures contract name  

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": int(time.time()),
      "channel": "futures.usertrades",
      "event": "subscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": int(time.time()),
      "channel": "futures.usertrades",
      "event": "subscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.usertrades",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.usertrades",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.usertrades",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  User trades notification

**Notify user trades update.**

###  Notify

  * channel

`futures.usertrades`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`contract` | String | Futures contract name  
`create_time` | Integer | Create time  
`create_time_ms` | Integer | Create time in milliseconds  
`create_time_us` | Integer | Same as the `create_time` field, microsecond precision  
`id` | String | Trades id  
`order_id` | String | Order Id  
`price` | String | Price  
`size` | String/Integer | Trades size  
`role` | String | User role (maker/taker)  
`text` | String | Order Custom Information: Users can use this field to set a custom ID. User-defined fields must meet the following conditions:  
  
1\. Must start with `t-`  
2\. Excluding `t-`, the length cannot exceed 28 bytes  
3\. Input content can only contain numbers, letters, underscores (_), hyphens (-), or dots (.)  
  
Besides user-defined information, the following are internal reserved fields indicating order sources:  
  
\- web: Web  
\- api: API Call  
\- app: Mobile App  
\- auto_deleveraging: Auto deleveraging  
\- liquidation: Legacy classic mode position forced liquidation  
\- liq-xxx: a. New classic mode position forced liquidation, including isolated margin, one-way cross margin, two-way cross margin unhedged position forced liquidation. b. Unified account single-currency margin mode isolated margin forced liquidation  
\- hedge-liq-xxx: New classic mode two-way cross margin hedging part forced liquidation, which means closing both long and short positions simultaneously  
\- pm_liquidate: Unified account cross-currency margin mode forced liquidation  
\- comb_margin_liquidate: Unified account portfolio margin mode forced liquidation  
\- scm_liquidate: Unified account single-currency margin mode position forced liquidation  
\- insurance: Insurance  
\- clear: Contract delisting and clearance  
`fee` | Float | Fee deducted  
`point_fee` | Float | Points used to deduct fee  
`amend_text` | String | Amend note  
`biz_info` | String | Business info  
`close_size` | String | Close size  

    
    
    {
      "time": 1543205083,
      "time_ms": 1543205083123,
      "channel": "futures.usertrades",
      "event": "update",
      "result": [
        {
          "id": "3335259",
          "create_time": 1628736848,
          "create_time_ms": 1628736848321,
          "contract": "BTC_USDT",
          "order_id": "4872460",
          "size": "1",
          "price": "40000.4",
          "role": "maker",
          "text": "api",
          "fee": 0.0009290592,
          "point_fee": 0,
          "amend_text": "amend",
          "biz_info": "-",
          "close_size": "0"
        }
      ]
    }
    

Without `X-Gate-Size-Decimal: 1` header, `size` is integer:
    
    
    {
      "time": 1543205083,
      "time_ms": 1543205083123,
      "channel": "futures.usertrades",
      "event": "update",
      "result": [
        {
          "id": "3335259",
          "create_time": 1628736848,
          "create_time_ms": 1628736848321,
          "contract": "BTC_USDT",
          "order_id": "4872460",
          "size": 1,
          "price": "40000.4",
          "role": "maker",
          "text": "api",
          "fee": 0.0009290592,
          "point_fee": 0
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.usertrades`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "time": 1543205083,
      "time_ms": 1543205083123,
      "time_us": 1543205083123456,
      "channel": "futures.usertrades",
      "event": "update",
      "result": [
        {
          "id": "3335259",
          "create_time": 1628736848,
          "create_time_ms": 1628736848321,
          "create_time_us": 1628736848321000,
          "contract": "BTC_USDT",
          "order_id": "4872460",
          "size": 1,
          "price": "40000.4",
          "role": "maker",
          "text": "api",
          "fee": 0.0009290592,
          "point_fee": 0
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.usertrades`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "time": 1543205083,
      "time_ms": 1543205083123,
      "time_us": 1543205083123456,
      "channel": "futures.usertrades",
      "event": "update",
      "result": [
        {
          "id": "3335259",
          "create_time": 1628736848,
          "create_time_ms": 1628736848321,
          "create_time_us": 1628736848321000,
          "contract": "BTC_USDT",
          "order_id": "4872460",
          "size": 1,
          "price": "40000.4",
          "role": "maker",
          "text": "api",
          "fee": 0.0009290592,
          "point_fee": 0
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`user trades update.`

Unsubscribe `user trades update.`

###  Request

  * channel

`futures.usertrades`

  * event

`unsubscribe`

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": int(time.time()),
      "channel": "futures.usertrades",
      "event": "unsubscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": int(time.time()),
      "channel": "futures.usertrades",
      "event": "unsubscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.usertrades",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.usertrades",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.usertrades",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Liquidates API

**Provides a way to receive user liquidates info.**

WARNING

Authentication required.

##  Liquidates subscription

Subscribe`for user liquidates update.`

If you want to subscribe to liquidate updates in all contracts, use `!all` in contract list.

Subscribe `for user liquidates update.`

###  Request

  * channel

`futures.liquidates`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`user id` | String | yes | User id  
`contract` | String | yes | Futures contract name  

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": int(time.time()),
      "channel": "futures.liquidates",
      "event": "subscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": int(time.time()),
      "channel": "futures.liquidates",
      "event": "subscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.liquidates",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.liquidates",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.liquidates",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Liquidates notification

**Notify liquidates update.**

###  Notify

  * channel

`futures.liquidates`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`entry_price` | Float | Average entry price  
`fill_price` | Float | Average execution price  
`leverage` | Float | Leverage  
`liq_price` | Float | Liquidates price  
`margin` | Float | Margin  
`mark_price` | Float | Mark price  
`order_id` | Integer | Order id  
`order_price` | Float | Commission price  
`left` | String/Integer | Order unfilled quantity  
`order_size` | String/Integer | Original order size  
`size` | String/Integer | Liquidation size  
`time` | Integer | Time  
`time_ms` | Integer | Time in milliseconds  
`time_us` | Integer | Same as the `time` field, microsecond precision  
`user` | String | User id  
`contract` | String | Futures contract name  

    
    
    {
      "channel": "futures.liquidates",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "result": [
        {
          "entry_price": 209,
          "fill_price": 215.1,
          "left": "0",
          "leverage": 0.0,
          "liq_price": 213,
          "margin": 0.007816722941,
          "mark_price": 213,
          "order_id": 4093362,
          "order_price": 215.1,
          "order_size": "-124",
          "size": "-124.5",
          "time": 1541486601,
          "time_ms": 1541486601123,
          "contract": "BTC_USDT",
          "user": "1040xxxx"
        }
      ]
    }
    

Without `X-Gate-Size-Decimal: 1` header, `left`, `order_size`, and `size` are integers:
    
    
    {
      "channel": "futures.liquidates",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "result": [
        {
          "entry_price": 209,
          "fill_price": 215.1,
          "left": 0,
          "leverage": 0.0,
          "liq_price": 213,
          "margin": 0.007816722941,
          "mark_price": 213,
          "order_id": 4093362,
          "order_price": 215.1,
          "order_size": -124,
          "size": -124,
          "time": 1541486601,
          "time_ms": 1541486601123,
          "contract": "BTC_USDT",
          "user": "1040xxxx"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.liquidates`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.liquidates",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "time_us": 1541505434123456,
      "result": [
        {
          "entry_price": 209,
          "fill_price": 215.1,
          "left": 0,
          "leverage": 0.0,
          "liq_price": 213,
          "margin": 0.007816722941,
          "mark_price": 213,
          "order_id": 4093362,
          "order_price": 215.1,
          "order_size": -124,
          "size": -124,
          "time": 1541486601,
          "time_ms": 1541486601123,
          "time_us": 1541486601123000,
          "contract": "BTC_USDT",
          "user": "1040xxxx"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.liquidates`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.liquidates",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "time_us": 1541505434123456,
      "result": [
        {
          "entry_price": 209,
          "fill_price": 215.1,
          "left": 0,
          "leverage": 0.0,
          "liq_price": 213,
          "margin": 0.007816722941,
          "mark_price": 213,
          "order_id": 4093362,
          "order_price": 215.1,
          "order_size": -124,
          "size": -124,
          "time": 1541486601,
          "time_ms": 1541486601123,
          "time_us": 1541486601123000,
          "contract": "BTC_USDT",
          "user": "1040xxxx"
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`liquidates update.`

Unsubscribe `liquidates update.`

###  Request

  * channel

`futures.liquidates`

  * event

`unsubscribe`

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": int(time.time()),
      "channel": "futures.liquidates",
      "event": "unsubscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": int(time.time()),
      "channel": "futures.liquidates",
      "event": "unsubscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.liquidates",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.liquidates",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.liquidates",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Auto_deleverages API

**Provides a way to receive user auto deleverages info.**

WARNING

Authentication required.

##  Auto_deleverages subscription

Subscribe`for user auto_deleverages update.`

If you want to subscribe to auto deleverage updates in all contracts, use `!all` in contract list.

Subscribe `for user auto_deleverages update.`

###  Request

  * channel

`futures.auto_deleverages`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`user id` | String | yes | User id  
`contract` | String | yes | Futures contract name  

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": int(time.time()),
      "channel": "futures.auto_deleverages",
      "event": "subscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": int(time.time()),
      "channel": "futures.auto_deleverages",
      "event": "subscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.auto_deleverages",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.auto_deleverages",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.auto_deleverages",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Auto_deleverages notification

**Notify auto_deleverages update.**

###  Notify

  * channel

`futures.auto_deleverages`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`entry_price` | Float | Entry price  
`fill_price` | Float | Execution price  
`position_size` | String/Integer | Position size  
`trade_size` | String/Integer | Trade size  
`time` | Integer | Time  
`time_ms` | Integer | Time in milliseconds  
`time_us` | Integer | Same as the `time` field, microsecond precision  
`user` | String | User id  
`contract` | String | Futures contract name  
`pos_margin_mode` | String | Position margin mode  
`leverage` | String | Leverage  

    
    
    {
      "channel": "futures.auto_deleverages",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "result": [
        {
          "entry_price": 209,
          "fill_price": 215.1,
          "position_size": "10",
          "trade_size": "10",
          "time": 1541486601,
          "time_ms": 1541486601123,
          "contract": "BTC_USDT",
          "user": "1040",
          "pos_margin_mode": "cross",
          "leverage": "10"
        }
      ]
    }
    

Without `X-Gate-Size-Decimal: 1` header, `position_size` and `trade_size` are integers:
    
    
    {
      "channel": "futures.auto_deleverages",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "result": [
        {
          "entry_price": 209,
          "fill_price": 215.1,
          "position_size": 10,
          "trade_size": 10,
          "time": 1541486601,
          "time_ms": 1541486601123,
          "contract": "BTC_USDT",
          "user": "1040"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.auto_deleverages`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.auto_deleverages",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "time_us": 1541505434123456,
      "result": [
        {
          "entry_price": 209,
          "fill_price": 215.1,
          "position_size": 10,
          "trade_size": 10,
          "time": 1541486601,
          "time_ms": 1541486601123,
          "time_us": 1541486601123000,
          "contract": "BTC_USDT",
          "user": "1040"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.auto_deleverages`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.auto_deleverages",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "time_us": 1541505434123456,
      "result": [
        {
          "entry_price": 209,
          "fill_price": 215.1,
          "position_size": 10,
          "trade_size": 10,
          "time": 1541486601,
          "time_ms": 1541486601123,
          "time_us": 1541486601123000,
          "contract": "BTC_USDT",
          "user": "1040"
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`auto_deleverages update.`

Unsubscribe `auto_deleverages update.`

###  Request

  * channel

`futures.auto_deleverages`

  * event

`unsubscribe`

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": int(time.time()),
      "channel": "futures.auto_deleverages",
      "event": "unsubscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": int(time.time()),
      "channel": "futures.auto_deleverages",
      "event": "unsubscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.auto_deleverages",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.auto_deleverages",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.auto_deleverages",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Position_closes API

**Provides a way to receive user position closes info.**

WARNING

Authentication required.

##  Position_closes subscription

Subscribe`for user position_closes update.`

If you want to subscribe to position close updates in all contracts, use `!all` in contract list.

Subscribe `for user position_closes update.`

###  Request

  * channel

`futures.position_closes`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`user id` | String | yes | User id  
`contract` | String | yes | Futures contract name  

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
      "time": int(time.time()),
      "channel": "futures.position_closes",
      "event": "subscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
      "time": int(time.time()),
      "channel": "futures.position_closes",
      "event": "subscribe",
      "payload": ["20011", "BTC_USDT"],
      "auth": {
        "method": "api_key",
        "KEY": "xxxx",
        "SIGN": "xxxx"
      }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.position_closes",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.position_closes",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.position_closes",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Position_closes notification

**Notify position_closes update.**

###  Notify

  * channel

`futures.position_closes`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`contract` | String | Futures contract name  
`pnl` | Number | Profit & loss  
`side` | String | Side (long or short)  
`text` | String | Messages  
`time` | Integer | Time  
`time_ms` | Integer | Time in milliseconds  
`user` | String | User id  

    
    
    {
      "channel": "futures.position_closes",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "result": [
        {
          "contract": "BTC_USDT",
          "pnl": -0.000624354791,
          "side": "long",
          "text": "web",
          "time": 1547198562,
          "time_ms": 1547198562123,
          "user": "211xxxx"
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`position_closes update.`

Unsubscribe `position_closes update.`

###  Request

  * channel

`futures.position_closes`

  * event

`unsubscribe`

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.position_closes",
        "event": "unsubscribe",
        "payload": ["20011", "BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.position_closes",
        "event": "unsubscribe",
        "payload": ["20011", "BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.position_closes",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.position_closes",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.position_closes",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Balances API

**Provides a way to receive user balances info.**

WARNING

Authentication required.

##  Balances subscription

Subscribe`for user balances update.`

Subscribe `for user balances update.`

###  Request

  * channel

`futures.balances`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`user id` | String | yes | User id  

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.balances",
        "event": "subscribe",
        "payload": ["20011"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.balances",
        "event": "subscribe",
        "payload": ["20011"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.balances",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.balances",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.balances",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  balances notification

**Notify balances update.**

JSON updates may include `contract`. PB and SBE do not include this field.

###  Notify

  * channel

`futures.balances`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`balance` | Number | Balance after changed  
`change` | Number | Change  
`text` | String | Messages  
`time` | Integer | Time  
`time_ms` | Integer | Time in milliseconds  
`time_us` | Integer | Same as the `time` field, microsecond precision  
`type` | String | change type:  
dnw: deposit and withdrawal   
pnl：profit and loss   
refr: referrer fee   
fund: funding costs   
cross_settle: unified account settlement   
point_dnw: point card deposits and withdrawals   
point_fee: point fee   
point_refr: point referral fee   
bonus_dnw: deposit and withdrawal of experience money   
pv_dnw: deposit and withdraw position experience vouchers   
fee: trade fee  
`user` | String | User id  
`currency` | String | Transfer unit  
`contract` | String | Contract market for this balance change. Omitted when there is no contract market, or when the value is empty or `-`. JSON only  

    
    
    {
      "channel": "futures.balances",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "result": [
        {
          "balance": 9.998739899488,
          "change": -0.000002074115,
          "text": "BTC_USDT:3914424",
          "time": 1547199246,
          "time_ms": 1547199246123,
          "type": "fee",
          "user": "211xxx",
          "currency": "btc",
          "contract": "BTC_USDT"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.balances`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "channel": "futures.balances",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "time_us": 1541505434123456,
      "result": [
        {
          "balance": 9.998739899488,
          "change": -2.074115e-06,
          "text": "BTC_USDT:3914424",
          "time": 1547199246,
          "time_ms": 1547199246123,
          "time_us": 1547199246123000,
          "type": "fee",
          "user": "211xxx",
          "currency": "btc",
          "contract": "BTC_USDT"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.balances`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "channel": "futures.balances",
      "event": "update",
      "time": 1541505434,
      "time_ms": 1541505434123,
      "time_us": 1541505434123456,
      "result": [
        {
          "balance": 9.998739899488,
          "change": -2.074115e-06,
          "text": "BTC_USDT:3914424",
          "time": 1547199246,
          "time_ms": 1547199246123,
          "time_us": 1547199246123000,
          "type": "fee",
          "user": "211xxx",
          "currency": "btc",
          "contract": "BTC_USDT"
        }
      ]
    }
    

##  Cancel subscription

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.balances",
        "event": "unsubscribe",
        "payload": ["20011"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.balances",
        "event": "unsubscribe",
        "payload": ["20011"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.balances",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.balances",
    		"event":   "unsubscribe",
    		"payload": []interface{}{"20011"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.balances",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Reduce_risk_limits API

**Provides a way to receive user reduce risk limits info.**

WARNING

Authentication required.

##  Reduce_risk_limits subscription

Subscribe`for user reduce_risk_limits update.`

If you want to subscribe to reduce risk limit updates in all contracts, use `!all` in contract list.

Subscribe `for user reduce_risk_limits update.`

###  Request

  * channel

`futures.reduce_risk_limits`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`user id` | String | yes | User id  
`contract` | String | yes | Futures contract name  

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.reduce_risk_limits",
        "event": "subscribe",
        "payload": ["20011", "BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.reduce_risk_limits",
        "event": "subscribe",
        "payload": ["20011", "BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.reduce_risk_limits",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx", // replace with your API key
    			"SIGN":   "xxxx", // replace with your generated signature
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.reduce_risk_limits",
    		"event":   "subscribe",
    		"payload": []interface{}{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx", // replace with your API key
    			"SIGN":   "xxxx", // replace with your generated signature
    		},
    	}
    
    	msg, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("json marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Fatal("write error:", err)
    	}
    
    	_, resp, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("read error:", err)
    	}
    
    	fmt.Println(string(resp))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.reduce_risk_limits",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Reduce_risk_limits notification

**Notify reduce risk limits update.**

###  Notify

  * channel

`futures.reduce_risk_limits`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`cancel_orders` | Integer | Cancel orders  
`contract` | String | Contract name  
`leverage_max` | Integer | Leverage max  
`liq_price` | Float | Liquidates price  
`maintenance_rate` | Float | Maintenance rate  
`risk_limit` | Integer | Risk limit  
`time` | Integer | Time  
`time_ms` | Integer | Time in milliseconds  
`time_us` | Integer | Same as the `time` field, microsecond precision  
`user` | String | User id  

    
    
    {
      "time": 1551858330,
      "time_ms": 1551858330123,
      "channel": "futures.reduce_risk_limits",
      "event": "update",
      "result": [
        {
          "cancel_orders": 0,
          "contract": "BTC_USDT",
          "leverage_max": 10,
          "liq_price": 136.53,
          "maintenance_rate": 0.09,
          "risk_limit": 450,
          "time": 1551858330,
          "time_ms": 1551858330123,
          "user": "20011"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.reduce_risk_limits`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "time": 1551858330,
      "time_ms": 1551858330123,
      "time_us": 1551858330123456,
      "channel": "futures.reduce_risk_limits",
      "event": "update",
      "result": [
        {
          "cancel_orders": 0,
          "contract": "BTC_USDT",
          "leverage_max": 10,
          "liq_price": 136.53,
          "maintenance_rate": 0.09,
          "risk_limit": 450,
          "time": 1551858330,
          "time_ms": 1551858330123,
          "time_us": 1551858330123000,
          "user": "20011"
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.reduce_risk_limits`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "time": 1551858330,
      "time_ms": 1551858330123,
      "time_us": 1551858330123456,
      "channel": "futures.reduce_risk_limits",
      "event": "update",
      "result": [
        {
          "cancel_orders": 0,
          "contract": "BTC_USDT",
          "leverage_max": 10,
          "liq_price": 136.53,
          "maintenance_rate": 0.09,
          "risk_limit": 450,
          "time": 1551858330,
          "time_ms": 1551858330123,
          "time_us": 1551858330123000,
          "user": "20011"
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`reduce risk limits update.`

Unsubscribe `reduce risk limits update.`

###  Request

  * channel

`futures.reduce_risk_limits`

  * event

`unsubscribe`

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.reduce_risk_limits",
        "event": "unsubscribe",
        "payload": ["20011", "BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.reduce_risk_limits",
        "event": "unsubscribe",
        "payload": ["20011", "BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"bytes"
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("Dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.reduce_risk_limits",
    		"event":   "unsubscribe",
    		"payload": []string{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("JSON Marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal("Write error:", err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("Read error:", err)
    	}
    	fmt.Println(string(msg))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"bytes"
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("Dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.reduce_risk_limits",
    		"event":   "unsubscribe",
    		"payload": []string{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("JSON Marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal("Write error:", err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("Read error:", err)
    	}
    	fmt.Println(string(msg))
    }
    
    

#  Positions API

**Provides a way to receive user positions info.**

WARNING

Authentication required.

##  Positions subscription

Subscribe`for user positions update.`

If you want to subscribe to position updates in all contracts, use `!all` in contract list.

Subscribe `for user positions update.`

###  Request

  * channel

`futures.positions`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`user id` | String | yes | User id (This field is deprecated and is only used as a placeholder)  
`contract` | String | yes | Futures contract name  

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.positions",
        "event": "subscribe",
        "payload": ["20011", "BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.positions",
        "event": "subscribe",
        "payload": ["20011", "BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"bytes"
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("Dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.positions",
    		"event":   "subscribe",
    		"payload": []string{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("JSON Marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal("Write error:", err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("Read error:", err)
    	}
    	fmt.Println(string(msg))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"bytes"
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("Dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.positions",
    		"event":   "subscribe",
    		"payload": []string{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("JSON Marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal("Write error:", err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("Read error:", err)
    	}
    	fmt.Println(string(msg))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.positions",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Positions notification

**Notify positions update.**

###  Notify

  * channel

`futures.positions`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`contract` | String | Futures contract name  
`cross_leverage_limit` | Float | Cross margin leverage  
`entry_price` | Float | Entry price  
`history_pnl` | Float | History realized PNL  
`history_point` | Float | History realized POINT PNL  
`last_close_pnl` | Float | PNL of last position close  
`leverage` | Integer | Position leverage. 0 means cross margin; positive number means isolated margin  
`leverage_max` | Integer | Maximum leverage under current risk limit  
`liq_price` | Float | Deprecated  
`maintenance_rate` | Float | Maintenance rate under current risk limit  
`margin` | Float | Position margin  
`realised_pnl` | Float | Realized PNL  
`realised_point` | Float | Realized POINT PNL  
`risk_limit` | Integer | Position risk limit  
`size` | String/Integer | Contract size  
`time` | Integer | Update unix timestamp  
`time_ms` | Integer | Update unix timestamp in milliseconds  
`time_us` | Integer | Same as the `time` field, microsecond precision  
`user` | String | User id  
`update_id` | Integer | Message sequence number  
`pos_margin_mode` | String | Position margin mode  
`lever` | String | Leverage info (replacing legacy fields)  

    
    
    {
      "time": 1588212926,
      "time_ms": 1588212926123,
      "channel": "futures.positions",
      "event": "update",
      "result": [
        {
          "contract": "BTC_USDT",
          "cross_leverage_limit": 0,
          "entry_price": 40000.36666661111,
          "history_pnl": -0.000108569505,
          "history_point": 0,
          "last_close_pnl": -0.000050123368,
          "leverage": 0,
          "leverage_max": 100,
          "liq_price": 0.1,
          "maintenance_rate": 0.005,
          "margin": 49.999890611186,
          "mode": "single",
          "realised_pnl": -1.25e-8,
          "realised_point": 0,
          "risk_limit": 100,
          "size": "3",
          "time": 1628736848,
          "time_ms": 1628736848321,
          "user": "110xxxxx",
          "update_id": 170919,
          "pos_margin_mode": "cross",
          "lever": "10"
        }
      ]
    }
    

Without `X-Gate-Size-Decimal: 1` header, `size` is integer:
    
    
    {
      "time": 1588212926,
      "time_ms": 1588212926123,
      "channel": "futures.positions",
      "event": "update",
      "result": [
        {
          "contract": "BTC_USDT",
          "size": 3,
          "user": "110xxxxx",
          "update_id": 170919,
          "time": 1628736848,
          "time_ms": 1628736848321,
          "mode": "single",
          "leverage": 0,
          "leverage_max": 100
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.positions`
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    
    
    {
      "time": 1588212926,
      "time_ms": 1588212926123,
      "time_us": 1588212926123456,
      "channel": "futures.positions",
      "event": "update",
      "result": [
        {
          "contract": "BTC_USDT",
          "size": 3,
          "user": "110xxxxx",
          "update_id": 170919,
          "time": 1628736848,
          "time_ms": 1628736848321,
          "time_us": 1628736848321000,
          "mode": "single",
          "leverage": 0,
          "leverage_max": 100
        }
      ]
    }
    

On an OMS 3.0 connection with the request header `timeUnit: microsecond`, microsecond fields are added alongside the original fields.

`futures.positions`
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    
    
    
    {
      "time": 1588212926,
      "time_ms": 1588212926123,
      "time_us": 1588212926123456,
      "channel": "futures.positions",
      "event": "update",
      "result": [
        {
          "contract": "BTC_USDT",
          "size": 3,
          "user": "110xxxxx",
          "update_id": 170919,
          "time": 1628736848,
          "time_ms": 1628736848321,
          "time_us": 1628736848321000,
          "mode": "single",
          "leverage": 0,
          "leverage_max": 100
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`positions update.`

Unsubscribe `positions update.`

###  Request

  * channel

`futures.positions`

  * event

`unsubscribe`

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.positions",
        "event": "unsubscribe",
        "payload": ["20011", "BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.positions",
        "event": "unsubscribe",
        "payload": ["20011", "BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.positions",
    		"event":   "unsubscribe",
    		"payload": []string{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(string(msg))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.positions",
    		"event":   "unsubscribe",
    		"payload": []string{"20011", "BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(string(msg))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.positions",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Positions ADL API

**The channel for pushing users' ADL ranking information**

WARNING

Authentication required.

##  Positions adl subscription

Subscribe`for user positions adl update.`

If you want to subscribe to adl updates in all contracts, use `!all` in contract list.

Subscribe `for user positions adl update.`

###  Request

  * channel

`futures.position_adl_rank`

  * event

`subscribe`

  * params

Requestparameter | type | required | description  
---|---|---|---  
`contract` | String | yes | Futures contract name  
  
Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.position_adl_rank",
        "event": "subscribe",
        "payload": ["BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.position_adl_rank",
        "event": "subscribe",
        "payload": ["BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"bytes"
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("Dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.position_adl_rank",
    		"event":   "subscribe",
    		"payload": []string{"BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("JSON Marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal("Write error:", err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("Read error:", err)
    	}
    	fmt.Println(string(msg))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"bytes"
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("Dial error:", err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.position_adl_rank",
    		"event":   "subscribe",
    		"payload": []string{"BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal("JSON Marshal error:", err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal("Write error:", err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal("Read error:", err)
    	}
    	fmt.Println(string(msg))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.position_adl_rank",
      "event": "subscribe",
      "payload": [
        "BTC_USDT"
      ],
      "result": {
        "status": "success"
      }
    }
    

##  Positions adl notification

**Notify positions adl update.**

###  Notify

  * channel

`futures.position_adl_rank`

  * event

`update`

  * params

Notifyfield | type | description  
---|---|---  
`result` | Array | Array of objects  
Notifyfield | type | description  
---|---|---  
`contract` | String | Futures contract name  
`mode` | String | Position mode  
`rank_division` | Integer | Ranking tier (1～6, with 1 being the highest priority for ADL, and 5 being the lowest priority for ADL. 6: in liquidation, not included in ADL ranking)  
`time_ms` | Integer | The millisecond timestamp of the message push  
`user_id` | Integer | User Id  
      
    
    {
        "time": 1588212926,
        "time_ms": 1588212926123,
        "channel": "futures.position_adl_rank",
        "event": "update",
        "result": [
            {
                "contract": "BTC_USDT",
                "mode": "single",
                "rank_division": 1,
                "time_ms": 1588212926119,
                "user_id": 2124426495
            }
        ]
    }
    

##  Cancel subscription

Unsubscribe`positions adl update`

Unsubscribe `positions adl update`

###  Request

  * channel

`futures.position_adl_rank`

  * event

`unsubscribe`

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.position_adl_rank",
        "event": "unsubscribe",
        "payload": ["BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.position_adl_rank",
        "event": "unsubscribe",
        "payload": ["BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.position_adl_rank",
    		"event":   "unsubscribe",
    		"payload": []string{"BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(string(msg))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.position_adl_rank",
    		"event":   "unsubscribe",
    		"payload": []string{"BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(string(msg))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.position_adl_rank",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Auto orders API

**Provides a way to receive user auto orders info.**

WARNING

Authentication required.

##  Auto orders subscription

Subscribe`for user auto orders update.`

If you want to subscribe to auto order updates in all contracts, use `!all` in contract list.

Subscribe `for user auto orders update.`

###  Request

  * channel

`futures.autoorders`

  * event

`subscribe`

  * params

parameter | type | required | description  
---|---|---|---  
`contract` | String | yes | Futures contract name  

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.autoorders",
        "event": "subscribe",
        "payload": ["BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.autoorders",
        "event": "subscribe",
        "payload": ["BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }
    }
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.autoorders",
    		"event":   "subscribe",
    		"payload": []string{"BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(string(msg))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.autoorders",
    		"event":   "subscribe",
    		"payload": []string{"BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(string(msg))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.autoorders",
      "event": "subscribe",
      "result": {
        "status": "success"
      }
    }
    

##  Auto orders notification

**Notify auto orders update.**

###  Notify

  * channel

`futures.autoorders`

  * event

`update`

  * params

field | type | description  
---|---|---  
`result` | Array | Array of objects  
field | type | description  
---|---|---  
`user` | Number | User id  
`trigger` | Object |   
`initial` | Object |   
`id` | Number | Auto order id  
`trade_id` | Number | Trade id  
`status` | String | Order status  
`reason` | String | Change reason  
`create_time` | Number | Create time  
`name` | String | Name  
`is_stop_order` | boolean | Is stop  
`stop_trigger` | Object |   
`order_type` | String | Take-profit/stop-loss types, detail to http api  
`me_order_id` | Number | Corresponding order ID of order take-profit/stop-loss.  

    
    
    {
      "time": 1596798126,
      "time_ms": 1596798126123,
      "channel": "futures.autoorders",
      "event": "update",
      "result": [
        {
          "user": 123456,
          "trigger": {
            "strategy_type": 0,
            "price_type": 0,
            "price": "10000",
            "rule": 2,
            "expiration": 86400
          },
          "initial": {
            "contract": "BTC_USDT",
            "size": "10",
            "price": "10000",
            "tif": "gtc",
            "text": "web",
            "iceberg": "0",
            "is_close": false,
            "is_reduce_only": false,
            "auto_size": ""
          },
          "id": 9256,
          "trade_id": 0,
          "status": "open",
          "reason": "",
          "create_time": 1596798126,
          "name": "price_autoorders",
          "is_stop_order": false,
          "stop_trigger": {
            "rule": 0,
            "trigger_price": "",
            "order_price": ""
          },
          "order_type": "close-long-order",
          "id_string": "9256",
          "me_order_id": "213867453823",
          "finish_time": 0,
          "finish_as": "",
          "parent_id": 0,
          "stop_profit_price": "",
          "stop_loss_price": "",
          "batch_id": "",
          "pos_margin_mode": "cross",
          "position_mode": "single",
          "leverage": "10",
          "mmr_trigger": {
            "rate": ""
          }
        }
      ]
    }
    

##  Cancel subscription

Unsubscribe`auto orders update.`

Unsubscribe `auto orders update.`

###  Request

  * channel

`futures.autoorders`

  * event

`unsubscribe`

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    req = {
        "time": int(time.time()),
        "channel": "futures.autoorders",
        "event": "unsubscribe",
        "payload": ["BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }}
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    import json, time
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    req = {
        "time": int(time.time()),
        "channel": "futures.autoorders",
        "event": "unsubscribe",
        "payload": ["BTC_USDT"],
        "auth": {
            "method": "api_key",
            "KEY": "xxxx",
            "SIGN": "xxxx"
        }}
    ws.send(json.dumps(req))
    print(ws.recv())
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":     time.Now().Unix(),
    		"channel": "futures.autoorders",
    		"event":   "unsubscribe",
    		"payload": []string{"BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(string(msg))
    }
    
    

Code example
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
      "time"
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	conn, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer conn.Close()
    
    	req := map[string]interface{}{
    		"time":     time.Now().Unix(),
    		"channel": "futures.autoorders",
    		"event":   "unsubscribe",
    		"payload": []string{"BTC_USDT"},
    		"auth": map[string]string{
    			"method": "api_key",
    			"KEY":    "xxxx",
    			"SIGN":   "xxxx",
    		},
    	}
    
    	reqBytes, err := json.Marshal(req)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	err = conn.WriteMessage(websocket.TextMessage, reqBytes)
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	_, msg, err := conn.ReadMessage()
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(string(msg))
    }
    
    

The above command returns JSON structured like this:
    
    
    {
      "time": 1545459681,
      "time_ms": 1545459681123,
      "channel": "futures.autoorders",
      "event": "unsubscribe",
      "result": {
        "status": "success"
      }
    }
    

#  Futures Account Trade

##  Websocket API

WebSocket API allows placing , canceling , amending , querying orders through a WebSocket connection.

###  Websocket API Client Api Request

`api` requests initiated from the client follow a common JSON format, which contains the following fields:

Field | Type | Required | Description  
---|---|---|---  
`time` | Integer | Yes | Request time in seconds. Gap between request time and server time must not exceed 60 seconds  
`id` | Integer | No | Optional request id which will be sent back by the server to help you identify which  
request the server responds to  
`channel` | String | Yes | WebSocket channel to subscribe to.  
`event` | String | Yes | Fixed as api  
`payload` | Object | Yes | Optional request detail parameters  
»`req_id` | String | Yes | Unique identifier of the message Provided by client.It will be returned in response message for  
identifying the corresponding request.  
»`timestamp` | String | Yes | Signature time in seconds  
»`api_key` | String | Yes | Gate APIv4 user key string  
»`signature` | String | Yes | Authentication signature generated using GateAPIv4 secret and request information,  
See[Websocket API Authentication](#Websocket API Authentication) section for details  
»`req_param` | []Byte | Yes | Request api param  
  
Note that the type of `payload.req_param` is channel specific, Take `futures.order_place` for example, `payload.req_param` same as apiv4 [/futures/{settle}/orders](/docs/developers/apiv4/en/futures/#opIdcreateFuturesOrder). You can place a limit order for BTC_USDT with example.

Code example
    
    
    #!/usr/bin/python
    
    import time
    import json
    import hmac
    import hashlib
    import websocket
    import threading
    
    
    API_KEY = "xxxxx"
    SECRET = "xxxxx"
    WS_URL = "wss://fx-ws.gateio.ws/v4/ws/usdt"
    CHANNEL_LOGIN = "futures.login"
    CHANNEL_ORDER_PLACE = "futures.order_place"
    
    def get_ts():
        return int(time.time())
    
    def get_ts_ms():
        return int(time.time() * 1000)
    
    def get_signature(secret, channel, request_param_bytes, ts):
        key = f"api\n{channel}\n{request_param_bytes.decode()}\n{ts}"
        return hmac.new(secret.encode(), key.encode(), hashlib.sha512).hexdigest()
    
    def build_login_request():
        ts = get_ts()
        req_id = f"{get_ts_ms()}-1"
        request_param = b""
    
        sign = get_signature(SECRET, CHANNEL_LOGIN, request_param, ts)
    
        payload = {
            "api_key": API_KEY,
            "signature": sign,
            "timestamp": str(ts),
            "req_id": req_id
        }
    
        return {
            "time": ts,
            "channel": CHANNEL_LOGIN,
            "event": "api",
            "payload": payload
        }
    
    
    def build_order_request():
        ts = get_ts()
        req_id = f"{get_ts_ms()}-2"
        order_param = {
            "contract": "BTC_USDT",
            "size": 6024,
            "iceberg": 0,
            "price": "3765",
            "tif": "gtc",
            "text": "t-my-custom-id",
            "stp_act": "-"
        }
    
    
        payload = {
            "req_id": req_id,
            "req_param": order_param
        }
    
        return {
            "time": ts,
            "channel": CHANNEL_ORDER_PLACE,
            "event": "api",
            "payload": payload
        }
    
    
    def on_message(ws, message):
        print(f"recv: {message}")
    
    def on_error(ws, error):
        print(f"error: {error}")
    
    def on_close(ws, close_status_code, close_msg):
        print("connection closed")
    
    def on_open(ws):
        print("WebSocket opened")
    
        login_payload = build_login_request()
        print("login payload:", login_payload)
        ws.send(json.dumps(login_payload))
    
        def delayed_order():
            time.sleep(2)
            order_payload = build_order_request()
            print("order payload:", order_payload)
            ws.send(json.dumps(order_payload))
    
        threading.Thread(target=delayed_order).start()
    
    if __name__ == "__main__":
        ws = websocket.WebSocketApp(
            WS_URL,
            on_message=on_message,
            on_error=on_error,
            on_close=on_close,
            on_open=on_open
        )
        ws.run_forever()
    
    

Code example
    
    
    #!/usr/bin/python
    
    import time
    import json
    import hmac
    import hashlib
    import websocket
    import threading
    
    
    API_KEY = "xxxxx"
    SECRET = "xxxxx"
    WS_URL = "wss://fx-ws.gateio.ws/v4/ws/usdt"
    CHANNEL_LOGIN = "futures.login"
    CHANNEL_ORDER_PLACE = "futures.order_place"
    
    def get_ts():
        return int(time.time())
    
    def get_ts_ms():
        return int(time.time() * 1000)
    
    def get_signature(secret, channel, request_param_bytes, ts):
        key = f"api\n{channel}\n{request_param_bytes.decode()}\n{ts}"
        return hmac.new(secret.encode(), key.encode(), hashlib.sha512).hexdigest()
    
    def build_login_request():
        ts = get_ts()
        req_id = f"{get_ts_ms()}-1"
        request_param = b""
    
        sign = get_signature(SECRET, CHANNEL_LOGIN, request_param, ts)
    
        payload = {
            "api_key": API_KEY,
            "signature": sign,
            "timestamp": str(ts),
            "req_id": req_id
        }
    
        return {
            "time": ts,
            "channel": CHANNEL_LOGIN,
            "event": "api",
            "payload": payload
        }
    
    
    def build_order_request():
        ts = get_ts()
        req_id = f"{get_ts_ms()}-2"
        order_param = {
            "contract": "BTC_USDT",
            "size": 6024,
            "iceberg": 0,
            "price": "3765",
            "tif": "gtc",
            "text": "t-my-custom-id",
            "stp_act": "-"
        }
    
    
        payload = {
            "req_id": req_id,
            "req_param": order_param
        }
    
        return {
            "time": ts,
            "channel": CHANNEL_ORDER_PLACE,
            "event": "api",
            "payload": payload
        }
    
    
    def on_message(ws, message):
        print(f"recv: {message}")
    
    def on_error(ws, error):
        print(f"error: {error}")
    
    def on_close(ws, close_status_code, close_msg):
        print("connection closed")
    
    def on_open(ws):
        print("WebSocket opened")
    
        login_payload = build_login_request()
        print("login payload:", login_payload)
        ws.send(json.dumps(login_payload))
    
        def delayed_order():
            time.sleep(2)
            order_payload = build_order_request()
            print("order payload:", order_payload)
            ws.send(json.dumps(order_payload))
    
        threading.Thread(target=delayed_order).start()
    
    if __name__ == "__main__":
        ws = websocket.WebSocketApp(
            WS_URL,
            on_message=on_message,
            on_error=on_error,
            on_close=on_close,
            on_open=on_open
        )
        ws.run_forever()
    
    

Code example
    
    
    package main
    
    import (
    	"crypto/hmac"
    	"crypto/sha512"
    	"crypto/tls"
    	"encoding/hex"
    	"encoding/json"
    	"fmt"
    	"net/url"
    	"strconv"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func GetApiSignature(secret, channel string, requestParam []byte, ts int64) string {
    	hash := hmac.New(sha512.New, []byte(secret))
    	key := fmt.Sprintf("%s\n%s\n%s\n%d", "api", channel, string(requestParam), ts)
    	hash.Write([]byte(key))
    	return hex.EncodeToString(hash.Sum(nil))
    }
    
    func main() {
    
    	// 1. login
    	apiKey := "xxxxx"
    	secret := "xxxxx"
    	requestParam := ""
    	channel := "futures.login"
    	ts := time.Now().Unix()
    	requestId := fmt.Sprintf("%d-%d", time.Now().UnixMilli(), 1)
    
    	req := ApiRequest{
    		Time:    ts,
    		Channel: "futures.login",
    		Event:   "api",
    		Payload: ApiPayload{
    			ApiKey:       apiKey,
    			Signature:    GetApiSignature(secret, channel, []byte(requestParam), ts),
    			Timestamp:    strconv.FormatInt(ts, 10),
    			RequestId:    requestId,
    			RequestParam: []byte(requestParam),
    		},
    	}
    
    	fmt.Println(GetApiSignature(secret, channel, []byte(requestParam), ts))
    	marshal, _ := json.Marshal(req)
    	fmt.Println(string(marshal))
    
    	// connect the ws
    	u := url.URL{Scheme: "wss", Host: "fx-ws.gateio.ws", Path: "/v4/ws/usdt"}
    	websocket.DefaultDialer.TLSClientConfig = &tls.Config{RootCAs: nil, InsecureSkipVerify: true}
    	c, _, err := websocket.DefaultDialer.Dial(u.String(), nil)
    	if err != nil {
    		panic(err)
    	}
    	c.SetPingHandler(nil)
    
    	// read msg
    	go func() {
    		for {
    			_, message, err := c.ReadMessage()
    			if err != nil {
    				c.Close()
    				panic(err)
    			}
    			fmt.Printf("recv: %s\n", message)
    		}
    	}()
    
    	err = c.WriteMessage(websocket.TextMessage, marshal)
    	if err != nil {
    		panic(err)
    	}
    	time.Sleep(2 * time.Second)
    
    	//ws create an order
    	orderParam := OrderParam{
    		Contract: "BTC_USDT",
    		Size:     6024,
    		Iceberg:  0,
    		Price:    "3765",
    		Tif:      "gtc",
    		Text:     "t-my-custom-id",
    		StpAct:   false,
    	}
    	orderParamBytes, _ := json.Marshal(orderParam)
    
    	order_place := ApiRequest{
    		Time:    ts,
    		Channel: "futures.order_place",
    		Event:   "api",
    		Payload: ApiPayload{
    			RequestId:    requestId,
    			RequestParam: []byte(orderParamBytes),
    		},
    	}
    	orderReqByte, _ := json.Marshal(order_place)
    	err = c.WriteMessage(websocket.TextMessage, orderReqByte)
    
    	if err != nil {
    		panic(err)
    	}
    
    	select {}
    }
    
    type ApiRequest struct {
    	App     string     `json:"app,omitempty"`
    	Time    int64      `json:"time"`
    	Id      *int64     `json:"id,omitempty"`
    	Channel string     `json:"channel"`
    	Event   string     `json:"event"`
    	Payload ApiPayload `json:"payload"`
    }
    type ApiPayload struct {
    	ApiKey       string          `json:"api_key,omitempty"`
    	Signature    string          `json:"signature,omitempty"`
    	Timestamp    string          `json:"timestamp,omitempty"`
    	RequestId    string          `json:"req_id,omitempty"`
    	RequestParam json.RawMessage `json:"req_param,omitempty"`
    }
    
    type OrderParam struct {
    	Contract   string `json:"contract"`
    	Size       int64  `json:"size,omitempty"`
    	Iceberg    int64  `json:"iceberg,omitempty"`
    	Price      string `json:"price,omitempty"`
    	Close      bool   `json:"close,omitempty"`
    	ReduceOnly bool   `json:"reduce_only,omitempty"`
    	Tif        string `json:"tif,omitempty"`
    	Text       string `json:"text,omitempty"`
    	AutoSize   string `json:"auto_size,omitempty"`
    	StpAct     bool   `json:"stp_act,omitempty"`
    }
    
    

Code example
    
    
    package main
    
    import (
    	"crypto/hmac"
    	"crypto/sha512"
    	"crypto/tls"
    	"encoding/hex"
    	"encoding/json"
    	"fmt"
    	"net/url"
    	"strconv"
    	"time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func GetApiSignature(secret, channel string, requestParam []byte, ts int64) string {
    	hash := hmac.New(sha512.New, []byte(secret))
    	key := fmt.Sprintf("%s\n%s\n%s\n%d", "api", channel, string(requestParam), ts)
    	hash.Write([]byte(key))
    	return hex.EncodeToString(hash.Sum(nil))
    }
    
    func main() {
    
    	// 1. login
    	apiKey := "xxxxx"
    	secret := "xxxxx"
    	requestParam := ""
    	channel := "futures.login"
    	ts := time.Now().Unix()
    	requestId := fmt.Sprintf("%d-%d", time.Now().UnixMilli(), 1)
    
    	req := ApiRequest{
    		Time:    ts,
    		Channel: "futures.login",
    		Event:   "api",
    		Payload: ApiPayload{
    			ApiKey:       apiKey,
    			Signature:    GetApiSignature(secret, channel, []byte(requestParam), ts),
    			Timestamp:    strconv.FormatInt(ts, 10),
    			RequestId:    requestId,
    			RequestParam: []byte(requestParam),
    		},
    	}
    
    	fmt.Println(GetApiSignature(secret, channel, []byte(requestParam), ts))
    	marshal, _ := json.Marshal(req)
    	fmt.Println(string(marshal))
    
    	// connect the ws
    	u := url.URL{Scheme: "wss", Host: "fx-ws.gateio.ws", Path: "/v4/ws/usdt"}
    	websocket.DefaultDialer.TLSClientConfig = &tls.Config{RootCAs: nil, InsecureSkipVerify: true}
    	c, _, err := websocket.DefaultDialer.Dial(u.String(), http.Header{"timeUnit": []string{"microsecond"}})
    	if err != nil {
    		panic(err)
    	}
    	c.SetPingHandler(nil)
    
    	// read msg
    	go func() {
    		for {
    			_, message, err := c.ReadMessage()
    			if err != nil {
    				c.Close()
    				panic(err)
    			}
    			fmt.Printf("recv: %s\n", message)
    		}
    	}()
    
    	err = c.WriteMessage(websocket.TextMessage, marshal)
    	if err != nil {
    		panic(err)
    	}
    	time.Sleep(2 * time.Second)
    
    	//ws create an order
    	orderParam := OrderParam{
    		Contract: "BTC_USDT",
    		Size:     6024,
    		Iceberg:  0,
    		Price:    "3765",
    		Tif:      "gtc",
    		Text:     "t-my-custom-id",
    		StpAct:   false,
    	}
    	orderParamBytes, _ := json.Marshal(orderParam)
    
    	order_place := ApiRequest{
    		Time:    ts,
    		Channel: "futures.order_place",
    		Event:   "api",
    		Payload: ApiPayload{
    			RequestId:    requestId,
    			RequestParam: []byte(orderParamBytes),
    		},
    	}
    	orderReqByte, _ := json.Marshal(order_place)
    	err = c.WriteMessage(websocket.TextMessage, orderReqByte)
    
    	if err != nil {
    		panic(err)
    	}
    
    	select {}
    }
    
    type ApiRequest struct {
    	App     string     `json:"app,omitempty"`
    	Time    int64      `json:"time"`
    	Id      *int64     `json:"id,omitempty"`
    	Channel string     `json:"channel"`
    	Event   string     `json:"event"`
    	Payload ApiPayload `json:"payload"`
    }
    type ApiPayload struct {
    	ApiKey       string          `json:"api_key,omitempty"`
    	Signature    string          `json:"signature,omitempty"`
    	Timestamp    string          `json:"timestamp,omitempty"`
    	RequestId    string          `json:"req_id,omitempty"`
    	RequestParam json.RawMessage `json:"req_param,omitempty"`
    }
    
    type OrderParam struct {
    	Contract   string `json:"contract"`
    	Size       int64  `json:"size,omitempty"`
    	Iceberg    int64  `json:"iceberg,omitempty"`
    	Price      string `json:"price,omitempty"`
    	Close      bool   `json:"close,omitempty"`
    	ReduceOnly bool   `json:"reduce_only,omitempty"`
    	Tif        string `json:"tif,omitempty"`
    	Text       string `json:"text,omitempty"`
    	AutoSize   string `json:"auto_size,omitempty"`
    	StpAct     bool   `json:"stp_act,omitempty"`
    }
    
    

Client request example
    
    
    {
      "time": 1680772890,
      "channel": "futures.order_place",
      "event": "api",
      "payload": {
        "req_id": "xxxx",
        "req_param": {
          "contract": "BTC_USDT",
          "size": 10,
          "price": "80048.240000",
          "tif": "gtc",
          "text": "t-my-custom-id"
        }
      }
    }
    

###  Websocket API Server Response

Server response includes ack response to client requests and api result callback message updates. Server responses follow a common JSON format, which contains the following fields:

Field | Type | Description  
---|---|---  
`request_id` | String | Unique identifier of the message  
`header` | Map | Response meta info  
»`response_time` | String | Response send time in mill  
»`response_time_us` | Integer | Same as the `response_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`time_us` | Integer | Unix time in microseconds when the server sends the message. Pushed only when `timeUnit: microsecond` is enabled  
»`channel` | String | Request channel  
»`event` | String | Request event  
»`client_id` | String | Unique client id  
»`x_in_time` | Integer | time to receive the request (in microseconds)  
»`x_out_time` | Integer | time to return response (in microseconds)  
»`x_gate_ratelimit_requests_remain` | Integer | (For order placement/modification/cancel only) Remaining available requests in the current time window (hidden if 0)  
»`x_gate_ratelimit_limit` | Integer | (For order placement/modification/cancel only) Current rate limit cap (hidden if 0)  
»`x_gat_ratelimit_reset_timestamp` | Integer | (For order placement/modification/cancel only) If the current rate limit has been exceeded, this indicates the timestamp (in milliseconds) of the next available time window when access can be resumed. If the limit has not been exceeded, the response returns the current server time (in milliseconds)  
»`conn_id` | String | Connection ID established with the client (remains consistent for the same connection)  
»`conn_trace_id` | String | TraceId to establish connection with client  
»`trace_id` | String | TraceId for executing order operation  
`data` | Object | Response data of the request  
»`result` | Object | If this is ack response, result is the payload of the request, otherwise result is the response of the api  
»»`create_time_us` | Integer | Same as the `create_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»»`finish_time_us` | Integer | Same as the `finish_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`errs` | Object | It is only available when the request fails  
»»`label` | String | Denotes error type in string format  
»»`message` | String | Detailed error message  
  
Server ack response example
    
    
    {
      "request_id": "request-id-1",
      "ack": true,
      "header": {
        "response_time": "1681195121499",
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140031563c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gate_ratelimit_reset_timestamp": 1681195121499
      },
      "data": {
        "result": {
          "req_id": "request-id-1",
          "req_param": {
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31503.280000",
            "tif": "gtc",
            "text": "t-my-custom-id"
          }
        }
      }
    }
    

Server api response example
    
    
    {
      "request_id": "request-id-1",
      "ack": false,
      "header": {
        "response_time": "1681195121639",
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140031563c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gate_ratelimit_reset_timestamp": 1681195121639
      },
      "data": {
        "result": {
          "id": 74046511,
          "user": 6790020,
          "create_time": 1681195121.754,
          "finish_time": 1681195121.754,
          "finish_as": "filled",
          "status": "finished",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31503.3",
          "tif": "gtc",
          "fill_price": "31500",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Server ack response example
    
    
    {
      "request_id": "request-id-1",
      "ack": true,
      "header": {
        "response_time": "1681195121499",
        "response_time_us": 1681195121499000,
        "time_us": 1681195121499456,
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140031563c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gate_ratelimit_reset_timestamp": 1681195121499
      },
      "data": {
        "result": {
          "req_id": "request-id-1",
          "req_param": {
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31503.280000",
            "tif": "gtc",
            "text": "t-my-custom-id"
          }
        }
      }
    }
    

Server api response example
    
    
    {
      "request_id": "request-id-1",
      "ack": false,
      "header": {
        "response_time": "1681195121639",
        "response_time_us": 1681195121639000,
        "time_us": 1681195121639456,
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140031563c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gate_ratelimit_reset_timestamp": 1681195121639
      },
      "data": {
        "result": {
          "id": 74046511,
          "user": 6790020,
          "create_time": 1681195121.754,
          "create_time_us": 1681195121754000,
          "finish_time": 1681195121.754,
          "finish_time_us": 1681195121754000,
          "finish_as": "filled",
          "status": "finished",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31503.3",
          "tif": "gtc",
          "fill_price": "31500",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Server ack response example
    
    
    {
      "request_id": "request-id-1",
      "ack": true,
      "header": {
        "response_time": "1681195121499",
        "response_time_us": 1681195121499000,
        "time_us": 1681195121499456,
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140031563c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gate_ratelimit_reset_timestamp": 1681195121499
      },
      "data": {
        "result": {
          "req_id": "request-id-1",
          "req_param": {
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31503.280000",
            "tif": "gtc",
            "text": "t-my-custom-id"
          }
        }
      }
    }
    

Server api response example
    
    
    {
      "request_id": "request-id-1",
      "ack": false,
      "header": {
        "response_time": "1681195121639",
        "response_time_us": 1681195121639000,
        "time_us": 1681195121639456,
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140031563c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gate_ratelimit_reset_timestamp": 1681195121639
      },
      "data": {
        "result": {
          "id": 74046511,
          "user": 6790020,
          "create_time": 1681195121.754,
          "create_time_us": 1681195121754000,
          "finish_time": 1681195121.754,
          "finish_time_us": 1681195121754000,
          "finish_as": "filled",
          "status": "finished",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31503.3",
          "tif": "gtc",
          "fill_price": "31500",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

###  Error

Error object has the following format:

Field | Type | Description  
---|---|---  
`label` | String | Denotes error type in string format  
`message` | String | Detailed error message  
  
Explanation of rate limit-related error codes:

Code | Description  
---|---  
`100` | Internal rate limiting exception error  
`311` | Futures rate limit  
`312` | Futures rate limiting based on fill rate  
  
Error Response Notification example
    
    
    {
      "request_id": "request-id-1",
      "ack": false,
      "header": {
        "response_time": "1681195360034",
        "status": "401",
        "channel": "futures.login",
        "event": "api",
        "client_id": "::1-0x140001a2600",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "errs": {
          "label": "INVALID_KEY",
          "message": "Invalid key provided"
        }
      }
    }
    

Error Response Notification example（rate limit）
    
    
    {
      "request_id": "xxxx",
      "header": {
        "response_time": "1677816784084",
        "status": "429",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x14002ba2300",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_limit": 100,
        "x_gate_ratelimit_reset_timestamp": 1677816785084
      },
      "data": {
        "errs": {
          "label": "TOO_MANY_REQUESTS",
          "message": "Request Rate limit Exceeded (311)"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Error Response Notification example

Error Response Notification example（rate limit）
    
    
    {
      "request_id": "xxxx",
      "header": {
        "response_time": "1677816784084",
        "response_time_us": 1677816784084000,
        "time_us": 1677816784084456,
        "status": "429",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x14002ba2300",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_limit": 100,
        "x_gate_ratelimit_reset_timestamp": 1677816785084
      },
      "data": {
        "errs": {
          "label": "TOO_MANY_REQUESTS",
          "message": "Request Rate limit Exceeded (311)"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Error Response Notification example

Error Response Notification example（rate limit）
    
    
    {
      "request_id": "xxxx",
      "header": {
        "response_time": "1677816784084",
        "response_time_us": 1677816784084000,
        "time_us": 1677816784084456,
        "status": "429",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x14002ba2300",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_limit": 100,
        "x_gate_ratelimit_reset_timestamp": 1677816785084
      },
      "data": {
        "errs": {
          "label": "TOO_MANY_REQUESTS",
          "message": "Request Rate limit Exceeded (311)"
        }
      }
    }
    

##  Request timeout for 3.0 users

3.0 users can declare the client send time and an allowed timeout window on selected trading requests. A request that is already outside the window is rejected.

Put both fields in `payload.req_header`. Do not put them on the WebSocket handshake, and do not put them in `req_param`. The names are case-sensitive and must match the table below. Values must be decimal integer strings, in microseconds. The server does not generate the send time. A non-empty value is forwarded unchanged.

Field | Type | Required | Description  
---|---|---|---  
`X-Gate-Client-Send-Us` | `string` | No | Unix timestamp when the client sent the request, in microseconds. For example, `1700000000123456`  
`X-Gate-Timeout-Window-Us` | `string` | No | Timeout window in microseconds. For example, `500000` means 500 milliseconds  
  
These two parameters take effect in the matching engine. When both fields contain a valid value, the matching engine keeps the request valid only if:

`current time in microseconds - X-Gate-Client-Send-Us <= X-Gate-Timeout-Window-Us`

A request outside that window is rejected.

Supported channels:

  * `futures.order_place`
  * `futures.order_cancel`
  * `futures.order_amend`
  * `futures.order_cancel_cp`

`futures.order_batch_place`, `futures.order_cancel_ids`, `futures.order_list`, and `futures.order_status` do not forward these fields.

  * This applies only to 3.0 users. For other users, these fields are not forwarded.
  * The window check requires both fields. If only one is set, the server still forwards that non-empty value.
  * An empty string, or a value that is empty after trimming, is treated as omitted. Leading and trailing spaces are removed before forwarding.
  * This is separate from `x-gate-exptime`. `x-gate-exptime` is still an absolute expiration time in milliseconds, checked by the WebSocket service when the request arrives. Do not mix that millisecond unit with the microsecond fields above.

Pass the timeout fields when placing an order. Cancel, amend, and cancel-matched-open-orders use the same `req_header`. Replace `channel` and `req_param`. Login is unchanged.
    
    
    {
      "time": 1681195484,
      "channel": "futures.order_place",
      "event": "api",
      "payload": {
        "req_id": "request-id-1",
        "req_header": {
          "X-Gate-Client-Send-Us": "1700000000123456",
          "X-Gate-Timeout-Window-Us": "500000"
        },
        "req_param": {
          "contract": "BTC_USDT",
          "size": "1",
          "price": "50000",
          "tif": "gtc"
        }
      }
    }
    

##  Login

WARNING

Note: the GateAPIv4 key pair you used MUST have future Corresponding permissions(eg: order-place channel must have future write permissions), and your outbound IP address must be in the key's IP whitelist if its whitelist is enabled.

###  Login Request

Client Api Request

Payload format:

Field | Type | Required | Description  
---|---|---|---  
`req_id` | `string` | Yes | Request id which will be sent back by the server to help you identify which request the server responds to,  
it's different from outside's`id`  
`api_key` | `string` | Yes | Apiv4 key  
`headers` | `object` | Yes | Apiv4 custom header  
`signature` | `string` | Yes | Apiv4 signature  
`timestamp` | `string` | Yes | Unix timestamp in seconds  
  
WebSocket api operation authentication uses the same signature calculation method with Gate APIv4 API, i.e., `HexEncode(HMAC_SHA512(secret, signature_string))`, but has the following differences:

  1. Signature string concatenation method: `"<event>\n<channel>\n<req_param>\n<timestamp>"`, where `<event>`, `<channel>`,`<req_param>`, `<timestamp>` are corresponding request information
  2. `req_param` in `login` channel always empty string
  3. Authentication information are sent in request body in field `payload`.

Code example
    
    
    import hmac
    import hashlib
    import json
    import time
    import websocket
    import ssl
    
    def get_api_signature(secret, channel, request_param, ts):
        key = f"api\n{channel}\n{request_param}\n{ts}"
        hash_object = hmac.new(secret.encode(), key.encode(), hashlib.sha512)
        return hash_object.hexdigest()
    
    class ApiPayload:
        def __init__(self, api_key, signature, timestamp, req_id, request_param):
            self.api_key = api_key
            self.signature = signature
            self.timestamp = timestamp
            self.req_id = req_id
            self.request_param = request_param
    
    class ApiRequest:
        def __init__(self, ts, channel, event, payload):
            self.time = ts
            self.channel = channel
            self.event = event
            self.payload = payload
    
    def main():
        api_key = "YOUR_API_KEY"
        secret = "YOUR_API_SECRET"
        request_param = ""
        channel = "futures.login"
        ts = int(time.time())
        request_id = f"{int(time.time() * 1000)}-1"
    
        payload = ApiPayload(
            api_key=api_key,
            signature=get_api_signature(secret, channel, request_param, ts),
            timestamp=str(ts),
            req_id=request_id,
            request_param=request_param
        )
    
        req = ApiRequest(ts=ts, channel=channel, event="api", payload=payload)
    
        print(get_api_signature(secret, channel, request_param, ts))
    
        req_json = json.dumps(req, default=lambda o: o.__dict__)
        print(req_json)
    
        # Connect to WebSocket
        ws_url = "wss://fx-ws.gateio.ws/v4/ws/usdt"  # Replace with your WebSocket URL
        websocket.enableTrace(False)
        ws = websocket.create_connection(ws_url, sslopt={"cert_reqs": ssl.CERT_NONE})
    
        # Function to receive messages
        def recv_messages():
            while True:
                try:
                    message = ws.recv()
                    print(f"recv: {message}")
                except Exception as e:
                    print(f"Error receiving message: {e}")
                    ws.close()
                    break
    
        # Start receiving messages in a separate thread
        import threading
        receive_thread = threading.Thread(target=recv_messages)
        receive_thread.start()
    
        # Send the request
        ws.send(req_json)
    
        # Keep the main thread running
        receive_thread.join()
    
    if __name__ == "__main__":
        main()
    

Code example
    
    
    import hmac
    import hashlib
    import json
    import time
    import websocket
    import ssl
    
    def get_api_signature(secret, channel, request_param, ts):
        key = f"api\n{channel}\n{request_param}\n{ts}"
        hash_object = hmac.new(secret.encode(), key.encode(), hashlib.sha512)
        return hash_object.hexdigest()
    
    class ApiPayload:
        def __init__(self, api_key, signature, timestamp, req_id, request_param):
            self.api_key = api_key
            self.signature = signature
            self.timestamp = timestamp
            self.req_id = req_id
            self.request_param = request_param
    
    class ApiRequest:
        def __init__(self, ts, channel, event, payload):
            self.time = ts
            self.channel = channel
            self.event = event
            self.payload = payload
    
    def main():
        api_key = "YOUR_API_KEY"
        secret = "YOUR_API_SECRET"
        request_param = ""
        channel = "futures.login"
        ts = int(time.time())
        request_id = f"{int(time.time() * 1000)}-1"
    
        payload = ApiPayload(
            api_key=api_key,
            signature=get_api_signature(secret, channel, request_param, ts),
            timestamp=str(ts),
            req_id=request_id,
            request_param=request_param
        )
    
        req = ApiRequest(ts=ts, channel=channel, event="api", payload=payload)
    
        print(get_api_signature(secret, channel, request_param, ts))
    
        req_json = json.dumps(req, default=lambda o: o.__dict__)
        print(req_json)
    
        # Connect to WebSocket
        ws_url = "wss://fx-ws.gateio.ws/v4/ws/usdt"  # Replace with your WebSocket URL
        websocket.enableTrace(False)
        ws = websocket.create_connection(ws_url, sslopt={"cert_reqs": ssl.CERT_NONE}, header={"timeUnit": "microsecond"})
    
        # Function to receive messages
        def recv_messages():
            while True:
                try:
                    message = ws.recv()
                    print(f"recv: {message}")
                except Exception as e:
                    print(f"Error receiving message: {e}")
                    ws.close()
                    break
    
        # Start receiving messages in a separate thread
        import threading
        receive_thread = threading.Thread(target=recv_messages)
        receive_thread.start()
    
        # Send the request
        ws.send(req_json)
    
        # Keep the main thread running
        receive_thread.join()
    
    if __name__ == "__main__":
        main()
    

Code example
    
    
    package main
    
    import (
    	"crypto/hmac"
    	"crypto/sha512"
    	"crypto/tls"
    	"encoding/hex"
    	"encoding/json"
    	"fmt"
    	"github.com/gorilla/websocket"
    	"net/url"
    	"strconv"
    	"time"
    )
    
    func GetApiSignature(secret, channel string, requestParam []byte, ts int64) string {
    	hash := hmac.New(sha512.New, []byte(secret))
    	key := fmt.Sprintf("%s\n%s\n%s\n%d", "api", channel, string(requestParam), ts)
    	hash.Write([]byte(key))
    	return hex.EncodeToString(hash.Sum(nil))
    }
    
    // example WebSocket signature calculation implementation in go
    func main() {
    	apiKey := "YOUR_API_KEY"
    	secret := "YOUR_API_SECRET"
    	requestParam := ""
    	channel := "futures.login"
    	ts := time.Now().Unix()
    	requestId := fmt.Sprintf("%d-%d", time.Now().UnixMilli(), 1)
    
    	req := ApiRequest{
    		Time:    ts,
    		Channel: channel,
    		Event:   "api",
    		Payload: ApiPayload{
    			ApiKey:       apiKey,
    			Signature:    GetApiSignature(secret, channel, []byte(requestParam), ts),
    			Timestamp:    strconv.FormatInt(ts, 10),
    			RequestId:    requestId,
    			RequestParam: []byte(requestParam),
    		},
    	}
    
    	fmt.Println(GetApiSignature(secret, channel, []byte(requestParam), ts))
    
    	marshal, _ := json.Marshal(req)
    	fmt.Println(string(marshal))
    
    	// connect the ws
    	u := url.URL{Scheme: "wss", Host: "fx-ws.gateio.ws", Path: "/v4/ws/usdt"}
    	websocket.DefaultDialer.TLSClientConfig = &tls.Config{RootCAs: nil, InsecureSkipVerify: true}
    	c, _, err := websocket.DefaultDialer.Dial(u.String(), nil)
    	if err != nil {
    		panic(err)
    	}
    	c.SetPingHandler(nil)
    
    	// read msg
    	go func() {
    		for {
    			_, message, err := c.ReadMessage()
    			if err != nil {
    				c.Close()
    				panic(err)
    			}
    			fmt.Printf("recv: %s\n", message)
    		}
    	}()
    
    	err = c.WriteMessage(websocket.TextMessage, marshal)
    	if err != nil {
    		panic(err)
    	}
    
    	select {}
    }
    
    type ApiRequest struct {
    	App     string     `json:"app,omitempty"`
    	Time    int64      `json:"time"`
    	Id      *int64     `json:"id,omitempty"`
    	Channel string     `json:"channel"`
    	Event   string     `json:"event"`
    	Payload ApiPayload `json:"payload"`
    }
    type ApiPayload struct {
    	ApiKey       string          `json:"api_key,omitempty"`
    	Signature    string          `json:"signature,omitempty"`
    	Timestamp    string          `json:"timestamp,omitempty"`
    	RequestId    string          `json:"req_id,omitempty"`
    	RequestParam json.RawMessage `json:"req_param,omitempty"`
    }
    

Code example
    
    
    package main
    
    import (
    	"crypto/hmac"
    	"crypto/sha512"
    	"crypto/tls"
    	"encoding/hex"
    	"encoding/json"
    	"fmt"
    	"github.com/gorilla/websocket"
    	"net/url"
    	"strconv"
    	"time"
    	"net/http"
    )
    
    func GetApiSignature(secret, channel string, requestParam []byte, ts int64) string {
    	hash := hmac.New(sha512.New, []byte(secret))
    	key := fmt.Sprintf("%s\n%s\n%s\n%d", "api", channel, string(requestParam), ts)
    	hash.Write([]byte(key))
    	return hex.EncodeToString(hash.Sum(nil))
    }
    
    // example WebSocket signature calculation implementation in go
    func main() {
    	apiKey := "YOUR_API_KEY"
    	secret := "YOUR_API_SECRET"
    	requestParam := ""
    	channel := "futures.login"
    	ts := time.Now().Unix()
    	requestId := fmt.Sprintf("%d-%d", time.Now().UnixMilli(), 1)
    
    	req := ApiRequest{
    		Time:    ts,
    		Channel: channel,
    		Event:   "api",
    		Payload: ApiPayload{
    			ApiKey:       apiKey,
    			Signature:    GetApiSignature(secret, channel, []byte(requestParam), ts),
    			Timestamp:    strconv.FormatInt(ts, 10),
    			RequestId:    requestId,
    			RequestParam: []byte(requestParam),
    		},
    	}
    
    	fmt.Println(GetApiSignature(secret, channel, []byte(requestParam), ts))
    
    	marshal, _ := json.Marshal(req)
    	fmt.Println(string(marshal))
    
    	// connect the ws
    	u := url.URL{Scheme: "wss", Host: "fx-ws.gateio.ws", Path: "/v4/ws/usdt"}
    	websocket.DefaultDialer.TLSClientConfig = &tls.Config{RootCAs: nil, InsecureSkipVerify: true}
    	c, _, err := websocket.DefaultDialer.Dial(u.String(), http.Header{"timeUnit": []string{"microsecond"}})
    	if err != nil {
    		panic(err)
    	}
    	c.SetPingHandler(nil)
    
    	// read msg
    	go func() {
    		for {
    			_, message, err := c.ReadMessage()
    			if err != nil {
    				c.Close()
    				panic(err)
    			}
    			fmt.Printf("recv: %s\n", message)
    		}
    	}()
    
    	err = c.WriteMessage(websocket.TextMessage, marshal)
    	if err != nil {
    		panic(err)
    	}
    
    	select {}
    }
    
    type ApiRequest struct {
    	App     string     `json:"app,omitempty"`
    	Time    int64      `json:"time"`
    	Id      *int64     `json:"id,omitempty"`
    	Channel string     `json:"channel"`
    	Event   string     `json:"event"`
    	Payload ApiPayload `json:"payload"`
    }
    type ApiPayload struct {
    	ApiKey       string          `json:"api_key,omitempty"`
    	Signature    string          `json:"signature,omitempty"`
    	Timestamp    string          `json:"timestamp,omitempty"`
    	RequestId    string          `json:"req_id,omitempty"`
    	RequestParam json.RawMessage `json:"req_param,omitempty"`
    }
    

Request example
    
    
    {
      "time": 1681984544,
      "channel": "futures.login",
      "event": "api",
      "payload": {
        "api_key": "ea83fad2604399da16bf97e6eea772a6",
        "signature": "6fa3824c8141f2b2283108558ec50966d7caf749bf04a3b604652325b50b47d2343d569d848373d58e65c49d9622ba2e73dc25797abef11c9f20c07da741591e",
        "timestamp": "1681984544",
        "req_id": "request-1"
      }
    }
    

###  Login Notification

Result format:

Field | Type | Description  
---|---|---  
`request_id` | String | Unique identifier of the message  
`header` | Map | Response meta info  
»`response_time` | String | Response send time in mill  
»`channel` | String | Request channel  
»`event` | String | Request event  
»`client_id` | String | Unique client id  
»`x_in_time` | Integer | time to receive the request (in microseconds)  
»`x_out_time` | Integer | time to return response (in microseconds)  
»`conn_id` | String | Connection ID established with the client (remains consistent for the same connection)  
»`conn_trace_id` | String | TraceId to establish connection with client  
»`trace_id` | String | TraceId for executing order operation  
`data` | Object | Response data of the request  
»`result` | Object | If this is ack response, result is the payload of the request, otherwise result is the response of the api  
»»`api_key` | String | Login success apikey  
»»`uid` | String | Login user id  
»`errs` | Object | It is only available when the request fails  
»»`label` | String | Denotes error type in string format  
»»`message` | String | Detailed error message  
  
##  RPI liquidity access (Speed Bump)

API users can send the JSON boolean `rpi_taker_access: true` in a supported ordinary single-order request to accept the platform wait and obtain RPI (Retail Price Improvement) taker eligibility for that order. This parameter does not create RPI maker orders.

1.0 users and 3.0 users both support this field. Validation, the wait, and eligibility use the same rules.

###  Parameter

Set it in `payload.req_param` of `futures.order_place`.

`rpi_taker_access`: optional JSON boolean, default `false`.

  * `true`: accept the platform wait to obtain RPI taker eligibility for this order.
  * `false` or omitted: preserve existing order behavior.

The platform sets the wait, initially **20 ms** ; users cannot specify it. Total request latency also includes network and normal order processing time, so allow sufficient client timeout headroom. An order requiring the wait waits as a whole, regardless of whether RPI orders are available; the wait does not apply only to the portion matching RPI.

The wait does not reserve prices or quantities, or guarantee an RPI fill. The current order book, balance and original trading rules still apply. Waiting does not change `action_mode`. The protocol echo `ack: true` still does not mean that the order has been accepted or filled; its latency may also include the wait. Order results follow the existing response mode.

`x-gate-exptime` remains effective and waiting consumes its validity window. A request is rejected if too little time remains to complete the wait. If a timeout occurs or no final result arrives, query the order through the existing interfaces before deciding whether to retry.

Log in to the private WS API first. Replace the example `time` with the current Unix timestamp in seconds when sending the request.
    
    
    {
      "time": 1681986203,
      "channel": "futures.order_place",
      "event": "api",
      "payload": {
        "req_id": "rpi-mkt-1",
        "req_param": {
          "contract": "BTC_USDT",
          "size": "1",
          "price": "0",
          "tif": "ioc",
          "rpi_taker_access": true
        }
      }
    }
    

###  Supported orders

Supported ordersOrder | Condition  
---|---  
Market | `price` is `0` and `tif` is `ioc`  
Limit IOC | A valid limit price and `tif` is `ioc`  
Limit FOK | A valid limit price and `tif` is `fok`  
  
It applies only to a single `futures.order_place`. `futures.order_batch_place` ignores the field, does not return a new error, and does not wait. Amend and cancel do not use the field.

###  Errors

ErrorsCase | `label` | `message`  
---|---|---  
Limit GTC, or a limit order without `tif`, with `rpi_taker_access` `true` | `RPI_TAKER_ACCESS_NOT_SUPPORTED` | `GTC orders do not support rpi_taker_access`  
Another unsupported order type with `true` | `RPI_TAKER_ACCESS_NOT_SUPPORTED` | `order type does not support rpi_taker_access`  
A non-boolean value, such as `"true"` or `1` | `INVALID_PARAM` | `invalid rpi_taker_access`  
  
These errors are returned before the order is sent downstream.

##  Order Place

`futures.order_place`

You can place orders with this channel and event `api`.

**function as api below:**

These parameter errors mean that no order was placed by this request; correct the parameters before resubmitting. During the wait, the request may also return:

Order Place`label` | Meaning and handling  
---|---  
`EXPIRED_ORDER` | The request has expired or too little time remains to complete the wait. Adjust its expiry before resubmitting  
`REQUEST_CANCELLED` | The request was cancelled before the wait completed; the order was not submitted  
`RPI_TAKER_ACCESS_UNAVAILABLE` | The feature is temporarily unavailable; the order was not submitted. Retry later  
  
Other authentication, rate-limit and insufficient-funds errors follow the original rules.

For the REST equivalent, see the [order endpoint](/docs/developers/apiv4/en/futures/#opIdcreateFuturesOrder).

Login Response example
    
    
    {
      "request_id": "request-1",
      "header": {
        "response_time": "1681985856666",
        "status": "200",
        "channel": "futures.login",
        "event": "api",
        "clientId": "",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "result": {
          "api_key": "ea83fad2604399da16bf97e6eea772a6",
          "uid": "110284739"
        }
      }
    }
    

###  Order Place Request

Payload format:

Field | Type | Required | Description  
---|---|---|---  
`req_id` | `string` | Yes | Request id which will be sent back by the server to help you identify which request the server responds to,  
it's different from outside's`id`  
`req_param` | `object` | Yes | Api order model's json byte data, use api order model; api order model detail to[api](/docs/developers/apiv4/en/futures/#opIdcreateFuturesOrder)  
`req_header` | `object` | No | Apiv4 custom header  
  
`req_param` JSON byte data of the API order model:

Field | Type | Required | Description  
---|---|---|---  
`contract` | `string` | true | contract  
`size` | `int64` | true | Order size. Specify a positive number for bidding, a negative number for inquiry  
`iceberg` | `string` | false | Iceberg order display size. 0 means non-iceberg. Note that you will incur fees for the hidden size  
`price` | `string` | false | Order price. 0 means market order, with`tif` set to `ioc`  
`close` | `bool` | false | Set to`true` for closing the position, with `size` set to 0  
`reduce_only` | `bool` | false | Set to`true` to only reduce the order  
`tif` | `string` | false | Validity time  
`text` | `string` | false | User-defined information. If not empty, it must follow these rules：  
`auto_size` | `string` | false | Set the side to close a dual-mode position.`close_long` closes the long side, while `close_short` closes the short side. Note that `size` also needs to be set to 0  
`stp_act` | `string` | false | Self-trade prevention actions. Users can set self-trade prevention strategies through this field  
`market_order_slip_ratio` | `string` | false | The preset maximum slippage ratio (not representing actual slippage) for this market order is 0.03 representing the maximum slippage of 3%  
`rpi_taker_access` | `bool` | false | Whether to access RPI liquidity. Single order placement only. See RPI liquidity access (Speed Bump)  
  
`req_header` Custom header data:

Field | Type | Required | Description  
---|---|---|---  
`x-gate-exptime` | `string` | false | Specifies the expiration timestamp (in milliseconds). If the request time received by the WebSocket is later than the expiration time, the request will be rejected  
`X-Gate-Client-Send-Us` | `string` | false | Client send time in microseconds for 3.0 users. Send it together with `X-Gate-Timeout-Window-Us`. See Request timeout for 3.0 users  
`X-Gate-Timeout-Window-Us` | `string` | false | Timeout window in microseconds for 3.0 users. See Request timeout for 3.0 users  
  
####  Detail

**tif** : Validity time

  * gtc: Good Till Canceled
  * ioc: Immediate Or Cancelled, accepted only
  * poc: Pending Or Cancelled, for posted orders only, always incurs maker fees
  * fok: Fill Or Kill, must be completely filled or not filled at all

**text** : User-defined information. If not empty, it must follow these rules：

  * Must start with "t-"
  * Excluding "t-", the length cannot exceed 28 bytes
  * The input can only contain numbers, letters, underscores (_), hyphens (-), or dots (.)
  * If left empty, the default is apiv4-ws, from WebSocket
  * web: From the web
  * api: From the API
  * app: From the mobile app
  * auto_deleveraging: From ADL
  * liquidation: From liquidation
  * insurance: From insurance

**stp_act** ：Self-trade prevention actions. Users can set self-trade prevention strategies through this field

After the user joins the `STP Group`, they can use `stp_act` to limit their self-trade prevention strategy. If `stp_act` is not provided, the default strategy is `cn`. When the user is not part of the `STP group`, passing the parameter will return an error with `stp_act`. If the user does not use `stp_act` when placing an order, `stp_act` will return `-`.

  * cn: Cancel the latest order, cancel the new order and keep the old one
  * co: Cancel the oldest order, cancel the old order and keep the new one
  * cb: Cancel both, cancel both the new and old orders

Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    api_order = {
          "contract": "BTC_USDT",
          "size": 10,
          "price": "31503.280000",
          "tif": "gtc",
          "text": "t-my-custom-id"
        }
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(json.dumps(
        {"time": int(time.time()),
        "channel": "futures.order_place",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_order
        }}
    ))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    api_order = {
          "contract": "BTC_USDT",
          "size": 10,
          "price": "31503.280000",
          "tif": "gtc",
          "text": "t-my-custom-id"
        }
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send(json.dumps(
        {"time": int(time.time()),
        "channel": "futures.order_place",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_order
        }}
    ))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
        "crypto/hmac"
        "crypto/sha512"
        "crypto/tls"
        "encoding/hex"
        "encoding/json"
        "fmt"
        "github.com/gorilla/websocket"
        "net/url"
        "strconv"
        "time"
    )
    
    func main() {
    
    	// warn: you should login first before order
    
    	// connect the ws
    	u := url.URL{Scheme: "ws", Host: "xx.xx.xxx.xx:xxx", Path: "xxx"}
    	websocket.DefaultDialer.TLSClientConfig = &tls.Config{RootCAs: nil, InsecureSkipVerify: true}
    	c, _, err := websocket.DefaultDialer.Dial(u.String(), nil)
    	if err != nil {
    		panic(err)
    	}
    	c.SetPingHandler(nil)
    
    	// read msg
    	go func() {
    		for {
    			_, message, err := c.ReadMessage()
    			if err != nil {
    				c.Close()
    				panic(err)
    			}
    			fmt.Printf("recv: %s\n", message)
    		}
    	}()
    
    	err = c.WriteMessage(websocket.TextMessage, marshal)
    
    	//ws create an order
    	orderParam := orderParam{
    		Contract: "BTC_USDT",
    		size:     6024,
    		Iceberg:  0,
    		Price:    "3765",
    		Tif:      "gtc",
    		Text:     "t-my-custom-id",
    		Stp_act:  "-",
    	}
    	orderParamBytes, _ := json.Marshal(orderParam)
    	requestId := fmt.Sprintf("%d-%d", time.Now().UnixMilli(), 1)
    	order_place := ApiRequest{
    		Time:    time.Now().Unix(),
    		Channel: "futures.order_place",
    		Event:   "api",
    		Payload: ApiPayload{
    			RequestId:    requestId,
    			RequestParam: []byte(orderParamBytes),
    		},
    	}
    	orderReqByte, _ := json.Marshal(order_place)
    	err = c.WriteMessage(websocket.TextMessage, orderReqByte)
    
    	if err != nil {
    		panic(err)
    	}
    
    	select {}
    }
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
        "crypto/hmac"
        "crypto/sha512"
        "crypto/tls"
        "encoding/hex"
        "encoding/json"
        "fmt"
        "github.com/gorilla/websocket"
        "net/url"
        "strconv"
        "time"
    	"net/http"
    )
    
    func main() {
    
    	// warn: you should login first before order
    
    	// connect the ws
    	u := url.URL{Scheme: "ws", Host: "xx.xx.xxx.xx:xxx", Path: "xxx"}
    	websocket.DefaultDialer.TLSClientConfig = &tls.Config{RootCAs: nil, InsecureSkipVerify: true}
    	c, _, err := websocket.DefaultDialer.Dial(u.String(), http.Header{"timeUnit": []string{"microsecond"}})
    	if err != nil {
    		panic(err)
    	}
    	c.SetPingHandler(nil)
    
    	// read msg
    	go func() {
    		for {
    			_, message, err := c.ReadMessage()
    			if err != nil {
    				c.Close()
    				panic(err)
    			}
    			fmt.Printf("recv: %s\n", message)
    		}
    	}()
    
    	err = c.WriteMessage(websocket.TextMessage, marshal)
    
    	//ws create an order
    	orderParam := orderParam{
    		Contract: "BTC_USDT",
    		size:     6024,
    		Iceberg:  0,
    		Price:    "3765",
    		Tif:      "gtc",
    		Text:     "t-my-custom-id",
    		Stp_act:  "-",
    	}
    	orderParamBytes, _ := json.Marshal(orderParam)
    	requestId := fmt.Sprintf("%d-%d", time.Now().UnixMilli(), 1)
    	order_place := ApiRequest{
    		Time:    time.Now().Unix(),
    		Channel: "futures.order_place",
    		Event:   "api",
    		Payload: ApiPayload{
    			RequestId:    requestId,
    			RequestParam: []byte(orderParamBytes),
    		},
    	}
    	orderReqByte, _ := json.Marshal(order_place)
    	err = c.WriteMessage(websocket.TextMessage, orderReqByte)
    
    	if err != nil {
    		panic(err)
    	}
    
    	select {}
    }
    

Request example
    
    
    {
      "time": 1681195484,
      "channel": "futures.order_place",
      "event": "api",
      "payload": {
        "req_id": "request-id-1",
        "req_param": {
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31503.280000",
          "tif": "gtc",
          "text": "t-my-custom-id"
        }
      }
    }
    

###  Ack Notification

Ack Notification example for an order
    
    
    {
      "request_id": "request-id-1",
      "ack": true,
      "header": {
        "response_time": "1681195484268",
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140001a2600",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "conn_id": "5e74253e9c793974",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "req_id": "request-id-1",
          "req_header": null,
          "req_param": {
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31503.280000",
            "tif": "gtc",
            "text": "t-my-custom-id"
          }
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Ack Notification example for an order
    
    
    {
      "request_id": "request-id-1",
      "ack": true,
      "header": {
        "response_time": "1681195484268",
        "response_time_us": 1681195484268000,
        "time_us": 1681195484268456,
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140001a2600",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "conn_id": "5e74253e9c793974",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "req_id": "request-id-1",
          "req_header": null,
          "req_param": {
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31503.280000",
            "tif": "gtc",
            "text": "t-my-custom-id"
          }
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Ack Notification example for an order
    
    
    {
      "request_id": "request-id-1",
      "ack": true,
      "header": {
        "response_time": "1681195484268",
        "response_time_us": 1681195484268000,
        "time_us": 1681195484268456,
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140001a2600",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "conn_id": "5e74253e9c793974",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "req_id": "request-id-1",
          "req_header": null,
          "req_param": {
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31503.280000",
            "tif": "gtc",
            "text": "t-my-custom-id"
          }
        }
      }
    }
    

###  Order Place Notification

Return of order information for placing an order

Result format:

Field | Type | Description  
---|---|---  
`request_id` | String | Unique identifier of the message  
`ack` | Bool | The return of the "ack" message represents the WebSocket confirmation message(Currently exists in the order-place api).  
If "ack" is false(this field will not be returned), it means that the message is a response message, and you can determine if the request was successful   
by checking "data.errs".  
`header` | Map | Response meta info  
»`response_time` | String | Response send time in mill  
»`response_time_us` | Integer | Same as the `response_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`time_us` | Integer | Unix time in microseconds when the server sends the message. Pushed only when `timeUnit: microsecond` is enabled  
»`channel` | String | Request channel  
»`event` | String | Request event  
»`client_id` | String | Unique client id  
»`x_in_time` | Integer | time to receive the request (in microseconds)  
»`x_out_time` | Integer | time to return response (in microseconds)  
»`conn_trace_id` | String | TraceId to establish connection with client  
»`trace_id` | String | TraceId for executing order operation  
»`x_gate_ratelimit_requests_remain` | Integer | Remaining available requests in the current time window (hidden if 0)  
»`x_gate_ratelimit_limit` | Integer | Current rate limit cap (hidden if 0)  
»`x_gat_ratelimit_reset_timestamp` | Integer | If the current rate limit has been exceeded, this indicates the timestamp (in milliseconds) of the next available time window when access can be resumed. If the limit has not been exceeded, the response returns the current server time (in milliseconds)  
»`conn_id` | String | Connection ID established with the client (remains consistent for the same connection)  
`data` | Object | Response data of the request  
»`result` | Object | If this is ack response, result is the payload of the request, otherwise result is the response of the api  
»»`create_time_us` | Integer | Same as the `create_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»»`finish_time_us` | Integer | Same as the `finish_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`errs` | Object | It is only available when the request fails  
»»`label` | String | Denotes error type in string format  
»»`message` | String | Detailed error message  
  
Response Notification example
    
    
    {
      "request_id": "request-id-1",
      "ack": false,
      "header": {
        "response_time": "1681195484360",
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140001a2600",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "id": 74046514,
          "user": 6790020,
          "create_time": 1681195484.462,
          "finish_time": 1681195484.462,
          "finish_as": "filled",
          "status": "finished",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31503.3",
          "tif": "gtc",
          "fill_price": "31500",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Response Notification example
    
    
    {
      "request_id": "request-id-1",
      "ack": false,
      "header": {
        "response_time": "1681195484360",
        "response_time_us": 1681195484360000,
        "time_us": 1681195484360456,
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140001a2600",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "id": 74046514,
          "user": 6790020,
          "create_time": 1681195484.462,
          "create_time_us": 1681195484462000,
          "finish_time": 1681195484.462,
          "finish_time_us": 1681195484462000,
          "finish_as": "filled",
          "status": "finished",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31503.3",
          "tif": "gtc",
          "fill_price": "31500",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Response Notification example
    
    
    {
      "request_id": "request-id-1",
      "ack": false,
      "header": {
        "response_time": "1681195484360",
        "response_time_us": 1681195484360000,
        "time_us": 1681195484360456,
        "status": "200",
        "channel": "futures.order_place",
        "event": "api",
        "client_id": "::1-0x140001a2600",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "id": 74046514,
          "user": 6790020,
          "create_time": 1681195484.462,
          "create_time_us": 1681195484462000,
          "finish_time": 1681195484.462,
          "finish_time_us": 1681195484462000,
          "finish_as": "filled",
          "status": "finished",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31503.3",
          "tif": "gtc",
          "fill_price": "31500",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

##  Order Batch Place

`futures.order_batch_place`

You can batch place orders with this channel and event `api`.

**function as api below:**
    
    
    POST /futures/{settle}/batch_orders
    

###  Order Batch Place Request

Payload format:

Field | Type | Required | Description  
---|---|---|---  
`req_id` | `string` | Yes | Request id which will be sent back by the server to help you identify which request the server responds to,  
it's different from outside's`id`  
`req_param` | `object` | Yes | Api order model's json byte data, an array with api order model; api order model detail to[api](/docs/developers/apiv4/en/futures/#opIdcreateBatchFuturesOrder)  
`req_header` | `object` | No | Apiv4 custom header  
  
`req_param` The JSON byte data for the API order model can refer to a single order placement, or an array of multiple single orders. For details, refer to the order placement documentation.

`req_header` Custom header data:

Field | Type | Required | Description  
---|---|---|---  
`x-gate-exptime` | `string` | false | Specifies the expiration timestamp (in milliseconds). If the request time received by the WebSocket is later than the expiration time, the request will be rejected  
  
Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    api_order=[
          {
            "contract": "BTC_USDT",
            "size": 10,
            "price": "31403.180000",
            "tif": "gtc",
            "text": "t-my-custom-id"
          }
        ]
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_batch_place",
        "event": "api",
        "payload": {
            "header":{
                "x-gate-channel-id":"xxxx",
            },
            "req_id": "1ewq-3123w-5",
            "req_param": api_order
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    api_order=[
          {
            "contract": "BTC_USDT",
            "size": 10,
            "price": "31403.180000",
            "tif": "gtc",
            "text": "t-my-custom-id"
          }
        ]
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_batch_place",
        "event": "api",
        "payload": {
            "header":{
                "x-gate-channel-id":"xxxx",
            },
            "req_id": "1ewq-3123w-5",
            "req_param": api_order
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	apiOrder := []map[string]interface{}{
    		{
    			"contract": "BTC_USDT",
    			"size":     10,
    			"price":    "31403.180000",
    			"tif":      "gtc",
    			"text":     "t-my-custom-id",
    		},
    	}
    
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_batch_place",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"header": map[string]interface{}{
    				"x-gate-channel-id": "xxxx",
    			},
    			"req_id":    "1ewq-3123w-5",
    			"req_param": apiOrder,
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	apiOrder := []map[string]interface{}{
    		{
    			"contract": "BTC_USDT",
    			"size":     10,
    			"price":    "31403.180000",
    			"tif":      "gtc",
    			"text":     "t-my-custom-id",
    		},
    	}
    
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_batch_place",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"header": map[string]interface{}{
    				"x-gate-channel-id": "xxxx",
    			},
    			"req_id":    "1ewq-3123w-5",
    			"req_param": apiOrder,
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    
    

Request example
    
    
    {
      "time": 1681196536,
      "channel": "futures.order_batch_place",
      "event": "api",
      "payload": {
        "req_id": "request-id-6",
        "req_param": [
          {
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31403.180000",
            "tif": "gtc",
            "text": "t-my-custom-id"
          }
        ]
      }
    }
    

###  Order Batch Place Ack Notification

Ack Notification example
    
    
    {
      "request_id": "request-id-6",
      "ack": true,
      "header": {
        "response_time": "1681196536283",
        "status": "200",
        "channel": "futures.order_batch_place",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "req_id": "request-id-6",
          "req_header": null,
          "req_param": [
            {
              "contract": "BTC_USDT",
              "size": "10",
              "price": "31403.180000",
              "tif": "gtc",
              "text": "t-my-custom-id"
            }
          ]
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Ack Notification example
    
    
    {
      "request_id": "request-id-6",
      "ack": true,
      "header": {
        "response_time": "1681196536283",
        "response_time_us": 1681196536283000,
        "time_us": 1681196536283456,
        "status": "200",
        "channel": "futures.order_batch_place",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "req_id": "request-id-6",
          "req_header": null,
          "req_param": [
            {
              "contract": "BTC_USDT",
              "size": "10",
              "price": "31403.180000",
              "tif": "gtc",
              "text": "t-my-custom-id"
            }
          ]
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Ack Notification example
    
    
    {
      "request_id": "request-id-6",
      "ack": true,
      "header": {
        "response_time": "1681196536283",
        "response_time_us": 1681196536283000,
        "time_us": 1681196536283456,
        "status": "200",
        "channel": "futures.order_batch_place",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "req_id": "request-id-6",
          "req_header": null,
          "req_param": [
            {
              "contract": "BTC_USDT",
              "size": "10",
              "price": "31403.180000",
              "tif": "gtc",
              "text": "t-my-custom-id"
            }
          ]
        }
      }
    }
    

###  Order Batch Place Notification

Return of order information for batch placing order

Result format:

Field | Type | Description  
---|---|---  
`request_id` | String | Unique identifier of the message  
`ack` | Bool | The return of the "ack" message represents the WebSocket confirmation message(Currently exists in the order-place api).  
If "ack" is false(this field will not be returned), it means that the message is a response message, and you can determine if the request was successful   
by checking "data.errs".  
`header` | Map | Response meta info  
»`response_time` | String | Response send time in mill  
»`response_time_us` | Integer | Same as the `response_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`time_us` | Integer | Unix time in microseconds when the server sends the message. Pushed only when `timeUnit: microsecond` is enabled  
»`channel` | String | Request channel  
»`event` | String | Request event  
»`client_id` | String | Unique client id  
»`x_in_time` | Integer | time to receive the request (in microseconds)  
»`x_out_time` | Integer | time to return response (in microseconds)  
»`conn_trace_id` | String | TraceId to establish connection with client  
»`trace_id` | String | TraceId for executing order operation  
»`x_gate_ratelimit_requests_remain` | Integer | Remaining available requests in the current time window (hidden if 0)  
»`x_gate_ratelimit_limit` | Integer | Current rate limit cap (hidden if 0)  
»`x_gat_ratelimit_reset_timestamp` | Integer | If the current rate limit has been exceeded, this indicates the timestamp (in milliseconds) of the next available time window when access can be resumed. If the limit has not been exceeded, the response returns the current server time (in milliseconds)  
»`conn_id` | String | Connection ID established with the client (remains consistent for the same connection)  
`data` | Object | Response data of the request  
»`result` | Object | If this is ack response, result is the payload of the request, otherwise result is the response of the api  
»»`create_time_us` | Integer | Same as the `create_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`errs` | Object | It is only available when the request fails  
»»`label` | String | Denotes error type in string format  
»»`message` | String | Detailed error message  
  
Response Notification example
    
    
    {
      "request_id": "request-id-6",
      "ack": false,
      "header": {
        "response_time": "1681196536532",
        "status": "200",
        "channel": "futures.order_batch_place",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": [
          {
            "succeeded": true,
            "id": 74046545,
            "user": 6790020,
            "create_time": 1681196536.592,
            "status": "open",
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31403.2",
            "tif": "gtc",
            "left": "10",
            "fill_price": "0",
            "text": "t-my-custom-id",
            "tkfr": "0.0003",
            "mkfr": "0"
          }
        ]
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Response Notification example
    
    
    {
      "request_id": "request-id-6",
      "ack": false,
      "header": {
        "response_time": "1681196536532",
        "response_time_us": 1681196536532000,
        "time_us": 1681196536532456,
        "status": "200",
        "channel": "futures.order_batch_place",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": [
          {
            "succeeded": true,
            "id": 74046545,
            "user": 6790020,
            "create_time": 1681196536.592,
            "create_time_us": 1681196536592000,
            "status": "open",
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31403.2",
            "tif": "gtc",
            "left": "10",
            "fill_price": "0",
            "text": "t-my-custom-id",
            "tkfr": "0.0003",
            "mkfr": "0"
          }
        ]
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Response Notification example
    
    
    {
      "request_id": "request-id-6",
      "ack": false,
      "header": {
        "response_time": "1681196536532",
        "response_time_us": 1681196536532000,
        "time_us": 1681196536532456,
        "status": "200",
        "channel": "futures.order_batch_place",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": [
          {
            "succeeded": true,
            "id": 74046545,
            "user": 6790020,
            "create_time": 1681196536.592,
            "create_time_us": 1681196536592000,
            "status": "open",
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31403.2",
            "tif": "gtc",
            "left": "10",
            "fill_price": "0",
            "text": "t-my-custom-id",
            "tkfr": "0.0003",
            "mkfr": "0"
          }
        ]
      }
    }
    

##  Order Cancel

`futures.order_cancel`

You can cancel an open order with this channel and event `api`.

**function as api below:**
    
    
    DELETE /futures/{settle}/orders/{order_id}
    

###  Order Cancel Request

Payload format:

Field | Type | Required | Description  
---|---|---|---  
`req_id` | `string` | Yes | Request id which will be sent back by the server to help you identify which request the server responds to,  
it's different from outside's`id`  
`req_param` | `object` | Yes | Api cancel order, detail to[api](/docs/developers/apiv4/en/futures/#opIdcancelFuturesOrder)  
`req_header` | `object` | No | apiv4 custom header  
  
`req_param` API order model JSON data:

Field | Type | Required | Description  
---|---|---|---  
`order_id` | `string` | Yes | Order ID returned when the order was successfully created, or user specified custom ID (i.e.`text` field).  
  
`req_header` Custom header data:

Field | Type | Required | Description  
---|---|---|---  
`x-gate-exptime` | `string` | false | Specifies the expiration timestamp (in milliseconds). If the request time received by the WebSocket is later than the expiration time, the request will be rejected  
`X-Gate-Client-Send-Us` | `string` | false | Client send time in microseconds for 3.0 users. Send it together with `X-Gate-Timeout-Window-Us`. See Request timeout for 3.0 users  
`X-Gate-Timeout-Window-Us` | `string` | false | Timeout window in microseconds for 3.0 users. See Request timeout for 3.0 users  
  
Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    api_cancel_order = {
          "order_id": "74046514"
        }
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_cancel",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_cancel_order
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    api_cancel_order = {
          "order_id": "74046514"
        }
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_cancel",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_cancel_order
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	apiCancelOrder := map[string]interface{}{
    		"order_id": "74046514",
    	}
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_cancel",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "1ewq-3123w-5",
    			"req_param": toJSONString(apiCancelOrder),
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    func toJSONString(data interface{}) string {
    	bytes, _ := json.Marshal(data)
    	return string(bytes)
    }
    
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	apiCancelOrder := map[string]interface{}{
    		"order_id": "74046514",
    	}
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_cancel",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "1ewq-3123w-5",
    			"req_param": toJSONString(apiCancelOrder),
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    func toJSONString(data interface{}) string {
    	bytes, _ := json.Marshal(data)
    	return string(bytes)
    }
    
    

Order cancel request example
    
    
    {
      "time": 1681195485,
      "channel": "futures.order_cancel",
      "event": "api",
      "payload": {
        "req_id": "request-id-5",
        "req_param": {
          "order_id": "74046514"
        }
      }
    }
    

###  Order Status Notification

Result format:

Field | Type | Description  
---|---|---  
`request_id` | String | Unique identifier of the message  
`header` | Map | Response meta info  
»`response_time` | String | Response send time in mill  
»`response_time_us` | Integer | Same as the `response_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`time_us` | Integer | Unix time in microseconds when the server sends the message. Pushed only when `timeUnit: microsecond` is enabled  
»`channel` | String | Request channel  
»`event` | String | Request event  
»`client_id` | String | Unique client id  
»`x_in_time` | Integer | time to receive the request (in microseconds)  
»`x_out_time` | Integer | time to return response (in microseconds)  
»`conn_trace_id` | String | TraceId to establish connection with client  
»`trace_id` | String | TraceId for executing order operation  
»`x_gate_ratelimit_requests_remain` | Integer | Remaining available requests in the current time window (hidden if 0)  
»`x_gate_ratelimit_limit` | Integer | Current rate limit cap (hidden if 0)  
»`x_gat_ratelimit_reset_timestamp` | Integer | If the current rate limit has been exceeded, this indicates the timestamp (in milliseconds) of the next available time window when access can be resumed. If the limit has not been exceeded, the response returns the current server time (in milliseconds)  
»`conn_id` | String | Connection ID established with the client (remains consistent for the same connection)  
`data` | Object | Response data of the request  
»`result` | Object | Single order cancel response, detail to[api](/docs/developers/apiv4/en/futures/#opIdcancelFuturesOrder)  
»»`create_time_us` | Integer | Same as the `create_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»»`finish_time_us` | Integer | Same as the `finish_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`errs` | Object | It is only available when the request fails  
»»`label` | String | Denotes error type in string format  
»»`message` | String | Detailed error message  
  
Order status notification example
    
    
    {
      "request_id": "request-id-5",
      "header": {
        "response_time": "1681196536282",
        "status": "200",
        "channel": "futures.order_cancel",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "id": 74046543,
          "user": 6790020,
          "create_time": 1681196535.01,
          "finish_time": 1681196536.343,
          "finish_as": "cancelled",
          "status": "finished",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31303.2",
          "tif": "gtc",
          "left": "10",
          "fill_price": "0",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Order status notification example
    
    
    {
      "request_id": "request-id-5",
      "header": {
        "response_time": "1681196536282",
        "response_time_us": 1681196536282000,
        "time_us": 1681196536282456,
        "status": "200",
        "channel": "futures.order_cancel",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "id": 74046543,
          "user": 6790020,
          "create_time": 1681196535.01,
          "create_time_us": 1681196535010000,
          "finish_time": 1681196536.343,
          "finish_time_us": 1681196536343000,
          "finish_as": "cancelled",
          "status": "finished",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31303.2",
          "tif": "gtc",
          "left": "10",
          "fill_price": "0",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Order status notification example
    
    
    {
      "request_id": "request-id-5",
      "header": {
        "response_time": "1681196536282",
        "response_time_us": 1681196536282000,
        "time_us": 1681196536282456,
        "status": "200",
        "channel": "futures.order_cancel",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "id": 74046543,
          "user": 6790020,
          "create_time": 1681196535.01,
          "create_time_us": 1681196535010000,
          "finish_time": 1681196536.343,
          "finish_time_us": 1681196536343000,
          "finish_as": "cancelled",
          "status": "finished",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31303.2",
          "tif": "gtc",
          "left": "10",
          "fill_price": "0",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

##  Order Cancel All With Id List

You can cancel all open orders with this channel `futures.order_cancel_ids`.

Multiple distinct order IDs can be specified. Each request can cancel a maximum of 20 records.

**function as api below:**
    
    
    POST /futures/{settle}/batch_cancel_orders
    

###  Order Cancel All With Id List Request

Payload format:

Field | Type | Required | Description  
---|---|---|---  
`req_id` | `string` | Yes | request id which will be sent back by the server to help you identify which request the server responds to,  
it's different from outside's`id`  
`req_param` | `array` | Yes | Order ID List  
`req_header` | `object` | No | apiv4 custom header  
  
`req_header` Custom header data:

Field | Type | Required | Description  
---|---|---|---  
`x-gate-exptime` | `string` | false | Specifies the expiration timestamp (in milliseconds). If the request time received by the WebSocket is later than the expiration time, the request will be rejected  
  
Code example: Login is required before making requests
    
    
    #!/usr/bin/python
    
    import time
    import json
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    cancelWithIdsParam = ["1694883366","123"]
    ws.send(json.dumps({
        "time":int(time.time()),
        "channel":"futures.order_cancel_ids",
        "event":"api",
        "payload":{
            "req_id":"test_1",
            "req_param": cancelWithIdsParam
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    #!/usr/bin/python
    
    import time
    import json
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    cancelWithIdsParam = ["1694883366","123"]
    ws.send(json.dumps({
        "time":int(time.time()),
        "channel":"futures.order_cancel_ids",
        "event":"api",
        "payload":{
            "req_id":"test_1",
            "req_param": cancelWithIdsParam
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	timestamp := time.Now().Unix()
    	cancelWithIdsParam := []string{"1694883366", "123"}
    	channel := "futures.order_cancel_ids"
    
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	payload := map[string]interface{}{
    		"time":    timestamp,
    		"channel": channel,
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "test_1",
    			"req_param": cancelWithIdsParam,
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	timestamp := time.Now().Unix()
    	cancelWithIdsParam := []string{"1694883366", "123"}
    	channel := "futures.order_cancel_ids"
    
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	payload := map[string]interface{}{
    		"time":    timestamp,
    		"channel": channel,
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "test_1",
    			"req_param": cancelWithIdsParam,
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    

Client request example
    
    
    {
      "time": 1681986208,
      "channel": "futures.order_cancel_ids",
      "event": "api",
      "payload": {
        "req_id": "request-9",
        "req_param": [
          "1700664343",
          "123"
        ]
      }
    }
    

###  Order Cancel All With Id List Notification

Result format:

Field | Type | Description  
---|---|---  
`request_id` | String | Unique identifier of the message  
`header` | Map | response meta info  
»`response_time` | String | response send time in mill  
»`response_time_us` | Integer | Same as the `response_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`time_us` | Integer | Unix time in microseconds when the server sends the message. Pushed only when `timeUnit: microsecond` is enabled  
»`channel` | String | request channel  
»`event` | String | request event  
»`client_id` | String | Unique client id  
»`x_in_time` | Integer | time to receive the request (in microseconds)  
»`x_out_time` | Integer | time to return response (in microseconds)  
»`conn_id` | String | Connection ID established with the client (remains consistent for the same connection)  
»`conn_trace_id` | String | TraceId to establish connection with client  
»`trace_id` | String | TraceId for executing order operation  
`data` | Object | Response data of the request  
»`result` | Object | response detail to[api](/docs/developers/apiv4/en/futures/#opIdcancelBatchFutureOrders)  
»`errs` | Object | It is only available when the request fails  
»»`label` | String | denotes error type in string format  
»»`message` | String | detailed error message  
  
Order cancel notification example
    
    
    {
      "request_id": "request-9",
      "header": {
        "response_time": "1681986208564",
        "status": "200",
        "channel": "futures.order_cancel_ids",
        "event": "api",
        "client_id": "::1-0x140001623c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "result": [
          {
            "id": "1694883366",
            "user_id": 111,
            "succeeded": true
          },
          {
            "id": "123",
            "user_id": 111,
            "message": "ORDER_NOT_FOUND"
          }
        ]
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Order cancel notification example
    
    
    {
      "request_id": "request-9",
      "header": {
        "response_time": "1681986208564",
        "response_time_us": 1681986208564000,
        "time_us": 1681986208564456,
        "status": "200",
        "channel": "futures.order_cancel_ids",
        "event": "api",
        "client_id": "::1-0x140001623c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "result": [
          {
            "id": "1694883366",
            "user_id": 111,
            "succeeded": true
          },
          {
            "id": "123",
            "user_id": 111,
            "message": "ORDER_NOT_FOUND"
          }
        ]
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Order cancel notification example
    
    
    {
      "request_id": "request-9",
      "header": {
        "response_time": "1681986208564",
        "response_time_us": 1681986208564000,
        "time_us": 1681986208564456,
        "status": "200",
        "channel": "futures.order_cancel_ids",
        "event": "api",
        "client_id": "::1-0x140001623c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "result": [
          {
            "id": "1694883366",
            "user_id": 111,
            "succeeded": true
          },
          {
            "id": "123",
            "user_id": 111,
            "message": "ORDER_NOT_FOUND"
          }
        ]
      }
    }
    

##  Cancel matched open orders

`futures.order_cancel_cp`

You can cancel all matched open orders through this channel.

**This channel has the same function as the following APIV4:**
    
    
    DELETE /futures/{settle}/orders
    

###  Request

`payload` parameters:

Field | Type | Required | Description  
---|---|---|---  
`req_id` | `string` | Yes | Request id which will be sent back by the server to help you identify which request the server responds to,  
it's different from outside's`id`  
`req_param` | `object` | Yes | Details refer to[api](/docs/developers/apiv4/en/futures/#opIdcancelFuturesOrders)  
`req_header` | `object` | No | APIV4 custom request header  
  
`req_param` API order model JSON byte data:

Field | Type | Required | Description  
---|---|---|---  
`contract` | `string` | Yes | Contract  
`side` | `string` | No | All bids or asks. If not specified, both are included.  
  
`req_header` Custom header data:

Field | Type | Required | Description  
---|---|---|---  
`x-gate-exptime` | `string` | false | Specifies the expiration timestamp (in milliseconds). If the request time received by the WebSocket is later than the expiration time, the request will be rejected  
`X-Gate-Client-Send-Us` | `string` | false | Client send time in microseconds for 3.0 users. Send it together with `X-Gate-Timeout-Window-Us`. See Request timeout for 3.0 users  
`X-Gate-Timeout-Window-Us` | `string` | false | Timeout window in microseconds for 3.0 users. See Request timeout for 3.0 users  
  
Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    api_cancel_all_order = {
          "contract": "BTC_USDT",
          "side": "bid"
        }
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_cancel_cp",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_cancel_all_order
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    api_cancel_all_order = {
          "contract": "BTC_USDT",
          "side": "bid"
        }
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_cancel_cp",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_cancel_all_order
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	apiCancelAllOrder := map[string]interface{}{
    		"contract": "BTC_USDT",
    		"side":     "bid",
    	}
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_cancel_cp",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "1ewq-3123w-5",
    			"req_param": toJSONString(apiCancelAllOrder),
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    func toJSONString(data interface{}) string {
    	bytes, _ := json.Marshal(data)
    	return string(bytes)
    }
    
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	apiCancelAllOrder := map[string]interface{}{
    		"contract": "BTC_USDT",
    		"side":     "bid",
    	}
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_cancel_cp",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "1ewq-3123w-5",
    			"req_param": toJSONString(apiCancelAllOrder),
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    func toJSONString(data interface{}) string {
    	bytes, _ := json.Marshal(data)
    	return string(bytes)
    }
    
    

Client request example
    
    
    {
      "time": 1681196537,
      "channel": "futures.order_cancel_cp",
      "event": "api",
      "payload": {
        "req_id": "request-id-7",
        "req_param": {
          "contract": "BTC_USDT",
          "side": "bid"
        }
      }
    }
    

###  Response result

Response parameters:

Field | Type | Description  
---|---|---  
`request_id` | String | Corresponding request ID  
`header` | Map | Response meta information  
»`response_time` | String | Response send time (in milliseconds)  
»`response_time_us` | Integer | Same as the `response_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`time_us` | Integer | Unix time in microseconds when the server sends the message. Pushed only when `timeUnit: microsecond` is enabled  
»`channel` | String | Request channel  
»`event` | String | Request`event`  
»`client_id` | String | Unique client ID  
»`x_in_time` | Integer | Time when ws receives the request (in microseconds)  
»`x_out_time` | Integer | Time when ws returns the response (in microseconds)  
»`conn_id` | String | Connection ID established with the client (remains consistent for the same connection)  
»`conn_trace_id` | String | TraceId to establish connection with client  
»`trace_id` | String | TraceId for executing order operation  
»`x_gate_ratelimit_requests_remain` | Integer | Remaining available requests in the current time window (hidden if 0)  
»`x_gate_ratelimit_limit` | Integer | Current rate limit cap (hidden if 0)  
»`x_gat_ratelimit_reset_timestamp` | Integer | If the current rate limit has been exceeded, this indicates the timestamp (in milliseconds) of the next available time window when access can be resumed. If the limit has not been exceeded, the response returns the current server time (in milliseconds)  
`data` | Object | Response data of the request  
»`result` | Object | Details refer to[api](/docs/developers/apiv4/en/futures/#opIdcancelFuturesOrders)  
»»`create_time_us` | Integer | Same as the `create_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»»`finish_time_us` | Integer | Same as the `finish_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`errs` | Object | Only available when the request fails  
»»`label` | String | Error type  
»»`message` | String | Detailed error message  
  
Order cancel response example
    
    
    {
      "request_id": "request-id-7",
      "header": {
        "response_time": "1681196537567",
        "status": "200",
        "channel": "futures.order_cancel_cp",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": [
          {
            "id": 74046545,
            "user": 6790020,
            "create_time": 1681196536.592,
            "finish_time": 1681196537.626,
            "finish_as": "cancelled",
            "status": "finished",
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31403.2",
            "tif": "gtc",
            "left": "10",
            "fill_price": "0",
            "text": "t-my-custom-id",
            "tkfr": "0.0003",
            "mkfr": "0",
            "stp_id": 2,
            "stp_act": "cn",
            "amend_text": "-"
          }
        ]
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Order cancel response example
    
    
    {
      "request_id": "request-id-7",
      "header": {
        "response_time": "1681196537567",
        "response_time_us": 1681196537567000,
        "time_us": 1681196537567456,
        "status": "200",
        "channel": "futures.order_cancel_cp",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": [
          {
            "id": 74046545,
            "user": 6790020,
            "create_time": 1681196536.592,
            "create_time_us": 1681196536592000,
            "finish_time": 1681196537.626,
            "finish_time_us": 1681196537626000,
            "finish_as": "cancelled",
            "status": "finished",
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31403.2",
            "tif": "gtc",
            "left": "10",
            "fill_price": "0",
            "text": "t-my-custom-id",
            "tkfr": "0.0003",
            "mkfr": "0",
            "stp_id": 2,
            "stp_act": "cn",
            "amend_text": "-"
          }
        ]
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Order cancel response example
    
    
    {
      "request_id": "request-id-7",
      "header": {
        "response_time": "1681196537567",
        "response_time_us": 1681196537567000,
        "time_us": 1681196537567456,
        "status": "200",
        "channel": "futures.order_cancel_cp",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": [
          {
            "id": 74046545,
            "user": 6790020,
            "create_time": 1681196536.592,
            "create_time_us": 1681196536592000,
            "finish_time": 1681196537.626,
            "finish_time_us": 1681196537626000,
            "finish_as": "cancelled",
            "status": "finished",
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31403.2",
            "tif": "gtc",
            "left": "10",
            "fill_price": "0",
            "text": "t-my-custom-id",
            "tkfr": "0.0003",
            "mkfr": "0",
            "stp_id": 2,
            "stp_act": "cn",
            "amend_text": "-"
          }
        ]
      }
    }
    

##  Order Amend

`futures.order_amend`

You can amend an open order with this channel and event `api`.

**function as api below:**
    
    
    PUT /futures/{settle}/orders/{order_id}
    

###  Order Amend Request

Payload format:

Field | Type | Required | Description  
---|---|---|---  
`req_id` | `string` | Yes | Request id which will be sent back by the server to help you identify which request the server responds to,  
it's different from outside's`id`  
`req_param` | `object` | Yes | Api amend order, detail to[api](/docs/developers/apiv4/en/futures/#opIdamendFuturesOrder)  
`req_header` | `object` | No | apiv4 custom header  
  
`req_header` Custom header data:

Field | Type | Required | Description  
---|---|---|---  
`x-gate-exptime` | `string` | false | Specifies the expiration timestamp (in milliseconds). If the request time received by the WebSocket is later than the expiration time, the request will be rejected  
`X-Gate-Client-Send-Us` | `string` | false | Client send time in microseconds for 3.0 users. Send it together with `X-Gate-Timeout-Window-Us`. See Request timeout for 3.0 users  
`X-Gate-Timeout-Window-Us` | `string` | false | Timeout window in microseconds for 3.0 users. See Request timeout for 3.0 users  
  
####  Detail descriptions

**size** : New order size, including filled part.

  * If new size is less than or equal to filled size, the order will be cancelled.
  * Order side must be identical to the original one.
  * Close order size cannot be changed.
  * For reduce only orders, increasing size may leads to other reduce only orders being cancelled.
  * If price is not changed, decreasing size will not change its precedence in order book, while increasing will move it to the last at current price.

Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    api_amend_order = {
          "order_id": "74046543",
          "price": "31303.180000"
        }
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_amend",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_amend_order
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    api_amend_order = {
          "order_id": "74046543",
          "price": "31303.180000"
        }
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_amend",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_amend_order
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	apiAmendOrder := map[string]interface{}{
    		"order_id": "74046543",
    		"price":    "31303.180000",
    	}
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_amend",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "1ewq-3123w-5",
    			"req_param": toJSONString(apiAmendOrder),
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    func toJSONString(data interface{}) string {
    	bytes, _ := json.Marshal(data)
    	return string(bytes)
    }
    
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	apiAmendOrder := map[string]interface{}{
    		"order_id": "74046543",
    		"price":    "31303.180000",
    	}
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_amend",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "1ewq-3123w-5",
    			"req_param": toJSONString(apiAmendOrder),
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    func toJSONString(data interface{}) string {
    	bytes, _ := json.Marshal(data)
    	return string(bytes)
    }
    
    

Client request example
    
    
    {
      "time": 1681196536,
      "channel": "futures.order_amend",
      "event": "api",
      "payload": {
        "req_id": "request-id-4",
        "req_param": {
          "order_id": "74046543",
          "price": "31303.180000"
        }
      }
    }
    

###  Order Amend Notification

Result format:

Field | Type | Description  
---|---|---  
`request_id` | String | Unique identifier of the message  
`header` | Map | Response meta info  
»`response_time` | String | Response send time in mill  
»`response_time_us` | Integer | Same as the `response_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`time_us` | Integer | Unix time in microseconds when the server sends the message. Pushed only when `timeUnit: microsecond` is enabled  
»`channel` | String | Request channel  
»`event` | String | Request event  
»`client_id` | String | Unique client id  
»`x_in_time` | Integer | time to receive the request (in microseconds)  
»`x_out_time` | Integer | time to return response (in microseconds)  
»`conn_trace_id` | String | TraceId to establish connection with client  
»`trace_id` | String | TraceId for executing order operation  
»`x_gate_ratelimit_requests_remain` | Integer | Remaining available requests in the current time window (hidden if 0)  
»`x_gate_ratelimit_limit` | Integer | Current rate limit cap (hidden if 0)  
»`x_gat_ratelimit_reset_timestamp` | Integer | If the current rate limit has been exceeded, this indicates the timestamp (in milliseconds) of the next available time window when access can be resumed. If the limit has not been exceeded, the response returns the current server time (in milliseconds)  
»`conn_id` | String | Connection ID established with the client (remains consistent for the same connection)  
`data` | Object | Response data of the request  
»`result` | Object | Response detail to[api](/docs/developers/apiv4/en/futures/#opIdamendFuturesOrder)  
»»`create_time_us` | Integer | Same as the `create_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`errs` | Object | It is only available when the request fails  
»»`label` | String | Denotes error type in string format  
»»`message` | String | Detailed error message  
  
Order amend notification example
    
    
    {
      "request_id": "request-id-4",
      "header": {
        "response_time": "1681196536251",
        "status": "200",
        "channel": "futures.order_amend",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "id": 74046543,
          "user": 6790020,
          "create_time": 1681196535.01,
          "status": "open",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31303.2",
          "tif": "gtc",
          "left": "10",
          "fill_price": "0",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Order amend notification example
    
    
    {
      "request_id": "request-id-4",
      "header": {
        "response_time": "1681196536251",
        "response_time_us": 1681196536251000,
        "time_us": 1681196536251456,
        "status": "200",
        "channel": "futures.order_amend",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "id": 74046543,
          "user": 6790020,
          "create_time": 1681196535.01,
          "create_time_us": 1681196535010000,
          "status": "open",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31303.2",
          "tif": "gtc",
          "left": "10",
          "fill_price": "0",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Order amend notification example
    
    
    {
      "request_id": "request-id-4",
      "header": {
        "response_time": "1681196536251",
        "response_time_us": 1681196536251000,
        "time_us": 1681196536251456,
        "status": "200",
        "channel": "futures.order_amend",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d",
        "x_gate_ratelimit_requests_remain": 99,
        "x_gate_ratelimit_limit": 100,
        "x_gat_ratelimit_reset_timestamp": 1736408263764
      },
      "data": {
        "result": {
          "id": 74046543,
          "user": 6790020,
          "create_time": 1681196535.01,
          "create_time_us": 1681196535010000,
          "status": "open",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31303.2",
          "tif": "gtc",
          "left": "10",
          "fill_price": "0",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

##  Order List

`futures.order_list`

You can list futures orders with this channel and event `api`.

**function as api below:**
    
    
    GET /futures/{settle}/orders
    

###  Order List Request

Payload format:

Field | Type | Required | Description  
---|---|---|---  
`req_id` | `string` | Yes | Request id which will be sent back by the server to help you identify which request the server responds to,  
it's different from outside's`id`  
`req_param` | `object` | Yes | Api list order, detail to[api](/docs/developers/apiv4/en/futures/#opIdlistFuturesOrders)  
  
Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    api_list_order = {
          "contract": "BTC_USDT",
          "status": "open"
        }
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_list",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_list_order
        }
    }
    ))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    api_list_order = {
          "contract": "BTC_USDT",
          "status": "open"
        }
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_list",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_list_order
        }
    }
    ))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	apiListOrder := map[string]interface{}{
    		"contract": "BTC_USDT",
    		"status":   "open",
    	}
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_list",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "1ewq-3123w-5",
    			"req_param": toJSONString(apiListOrder),
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    func toJSONString(data interface{}) string {
    	bytes, _ := json.Marshal(data)
    	return string(bytes)
    }
    
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	apiListOrder := map[string]interface{}{
    		"contract": "BTC_USDT",
    		"status":   "open",
    	}
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_list",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "1ewq-3123w-5",
    			"req_param": toJSONString(apiListOrder),
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    func toJSONString(data interface{}) string {
    	bytes, _ := json.Marshal(data)
    	return string(bytes)
    }
    
    

Client request example
    
    
    {
      "time": 1681196535,
      "channel": "futures.order_list",
      "event": "api",
      "payload": {
        "req_id": "request-id-3",
        "req_param": {
          "contract": "BTC_USDT",
          "status": "open"
        }
      }
    }
    

###  Order List Notification

Result format:

Field | Type | Description  
---|---|---  
`request_id` | String | Unique identifier of the message  
`header` | Map | Response meta info  
»`response_time` | String | Response send time in mill  
»`response_time_us` | Integer | Same as the `response_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`time_us` | Integer | Unix time in microseconds when the server sends the message. Pushed only when `timeUnit: microsecond` is enabled  
»`channel` | String | Request channel  
»`event` | String | Request event  
»`client_id` | String | Unique client id  
»`x_in_time` | Integer | time to receive the request (in microseconds)  
»`x_out_time` | Integer | time to return response (in microseconds)  
»`conn_id` | String | Connection ID established with the client (remains consistent for the same connection)  
»`conn_trace_id` | String | TraceId to establish connection with client  
»`trace_id` | String | TraceId for executing order operation  
`data` | Object | Signature time in seconds  
»`result` | Object | Response detail to[api](/docs/developers/apiv4/en/futures/#opIdlistFuturesOrders)  
»»`create_time_us` | Integer | Same as the `create_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»»`update_time_us` | Integer | Same as the `update_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»»`finish_time_us` | Integer | Same as the `finish_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`errs` | Object | It is only available when the request fails  
»»`label` | String | Denotes error type in string format  
»»`message` | String | Detailed error message  
  
Order list notification example
    
    
    {
      "request_id": "request-id-3",
      "header": {
        "response_time": "1681196536017",
        "status": "200",
        "channel": "futures.order_list",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "result": [
          {
            "id": 74046543,
            "user": 6790020,
            "create_time": 1681196535.01,
            "finish_time": 1681196535.01,
            "update_time": 1681196535.01,
            "finish_as": "filled",
            "status": "open",
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31403.2",
            "tif": "gtc",
            "left": "10",
            "fill_price": "0",
            "text": "t-my-custom-id",
            "tkfr": "0.0003",
            "mkfr": "0",
            "stp_id": 2,
            "stp_act": "cn",
            "amend_text": "-"
          }
        ]
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Order list notification example
    
    
    {
      "request_id": "request-id-3",
      "header": {
        "response_time": "1681196536017",
        "response_time_us": 1681196536017000,
        "time_us": 1681196536017456,
        "status": "200",
        "channel": "futures.order_list",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "result": [
          {
            "id": 74046543,
            "user": 6790020,
            "create_time": 1681196535.01,
            "create_time_us": 1681196535010000,
            "finish_time": 1681196535.01,
            "finish_time_us": 1681196535010000,
            "update_time": 1681196535.01,
            "update_time_us": 1681196535010000,
            "finish_as": "filled",
            "status": "open",
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31403.2",
            "tif": "gtc",
            "left": "10",
            "fill_price": "0",
            "text": "t-my-custom-id",
            "tkfr": "0.0003",
            "mkfr": "0",
            "stp_id": 2,
            "stp_act": "cn",
            "amend_text": "-"
          }
        ]
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Order list notification example
    
    
    {
      "request_id": "request-id-3",
      "header": {
        "response_time": "1681196536017",
        "response_time_us": 1681196536017000,
        "time_us": 1681196536017456,
        "status": "200",
        "channel": "futures.order_list",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "result": [
          {
            "id": 74046543,
            "user": 6790020,
            "create_time": 1681196535.01,
            "create_time_us": 1681196535010000,
            "finish_time": 1681196535.01,
            "finish_time_us": 1681196535010000,
            "update_time": 1681196535.01,
            "update_time_us": 1681196535010000,
            "finish_as": "filled",
            "status": "open",
            "contract": "BTC_USDT",
            "size": "10",
            "price": "31403.2",
            "tif": "gtc",
            "left": "10",
            "fill_price": "0",
            "text": "t-my-custom-id",
            "tkfr": "0.0003",
            "mkfr": "0",
            "stp_id": 2,
            "stp_act": "cn",
            "amend_text": "-"
          }
        ]
      }
    }
    

##  Order Status

`futures.order_status`

You can query an order with this channel and event `api`.

**function as api below:**
    
    
    GET /futures/{settle}/orders/{order_id}
    

###  Order Status Request

Payload format:

Field | Type | Required | Description  
---|---|---|---  
`req_id` | `string` | Yes | Request id which will be sent back by the server to help you identify which request the server responds to,  
it's different from outside's`id`  
`req_param` | `object` | Yes | Detail to[api](/docs/developers/apiv4/en/futures/#opIdgetFuturesOrder)  
  
`req_param` API order model JSON data:

Field | Type | Required | Description  
---|---|---|---  
`order_id` | `string` | Yes | Order ID returned when the order was successfully created, or user specified custom ID (i.e.`text` field).  
  
Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt")
    
    api_status_order = {
          "order_id": "74046543"
        }
    
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_status",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_status_order
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    import time
    import json
    
    # pip install websocket_client
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    
    api_status_order = {
          "order_id": "74046543"
        }
    
    ws.send(json.dumps({
        "time": int(time.time()),
        "channel": "futures.order_status",
        "event": "api",
        "payload": {
            "req_id": "1ewq-3123w-5",
            "req_param": api_status_order
        }
    }))
    
    print(ws.recv())
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	apiStatusOrder := map[string]interface{}{
    		"order_id": "74046543",
    	}
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_status",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "1ewq-3123w-5",
    			"req_param": toJSONString(apiStatusOrder),
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    func toJSONString(data interface{}) string {
    	bytes, _ := json.Marshal(data)
    	return string(bytes)
    }
    
    

Code example: Login is required before making requests
    
    
    package main
    
    import (
    	"encoding/json"
    	"fmt"
    	"log"
    	"time"
    
    	"github.com/gorilla/websocket"
    	"net/http"
    )
    
    func main() {
    	url := "wss://fx-ws.gateio.ws/v4/ws/usdt"
    	ws, _, err := websocket.DefaultDialer.Dial((url, http.Header{"timeUnit": []string{"microsecond"}, "X-Gate-Size-Decimal": []string{"1"}})
    	if err != nil {
    		log.Fatal("dial:", err)
    	}
    	defer ws.Close()
    
    	apiStatusOrder := map[string]interface{}{
    		"order_id": "74046543",
    	}
    
    	payload := map[string]interface{}{
    		"time":    time.Now().Unix(),
    		"channel": "futures.order_status",
    		"event":   "api",
    		"payload": map[string]interface{}{
    			"req_id":    "1ewq-3123w-5",
    			"req_param": toJSONString(apiStatusOrder),
    		},
    	}
    
    	msg, _ := json.Marshal(payload)
    	err = ws.WriteMessage(websocket.TextMessage, msg)
    	if err != nil {
    		log.Println("write:", err)
    		return
    	}
    
    	_, message, err := ws.ReadMessage()
    	if err != nil {
    		log.Println("read:", err)
    		return
    	}
    	fmt.Println(string(message))
    }
    
    func toJSONString(data interface{}) string {
    	bytes, _ := json.Marshal(data)
    	return string(bytes)
    }
    
    

Client request example
    
    
    {
      "time": 1681196535,
      "channel": "futures.order_status",
      "event": "api",
      "payload": {
        "req_id": "request-id-2",
        "req_param": {
          "order_id": "74046543"
        }
      }
    }
    

###  Order Status Notification

Result format:

Field | Type | Description  
---|---|---  
`request_id` | String | Unique identifier of the message  
`header` | Map | Response meta info  
»`response_time` | String | Response send time in mill  
»`response_time_us` | Integer | Same as the `response_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`time_us` | Integer | Unix time in microseconds when the server sends the message. Pushed only when `timeUnit: microsecond` is enabled  
»`channel` | String | Request channel  
»`event` | String | Request event  
»`client_id` | String | Unique client id  
»`x_in_time` | Integer | time to receive the request (in microseconds)  
»`x_out_time` | Integer | time to return response (in microseconds)  
»`conn_id` | String | Connection ID established with the client (remains consistent for the same connection)  
»`conn_trace_id` | String | TraceId to establish connection with client  
»`trace_id` | String | TraceId for executing order operation  
`data` | Object | Signature time in seconds  
»`result` | Object | Response detail to[api](/docs/developers/apiv4/en/futures/#opIdgetFuturesOrder)  
»»`create_time_us` | Integer | Same as the `create_time` field, microsecond precision. Pushed only when `timeUnit: microsecond` is enabled  
»`errs` | Object | It is only available when the request fails  
»»`label` | String | Denotes error type in string format  
»»`message` | String | Detailed error message  
  
Order status notification example
    
    
    {
      "request_id": "request-id-2",
      "header": {
        "response_time": "1681196535985",
        "status": "200",
        "channel": "futures.order_status",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "result": {
          "id": 74046543,
          "user": 6790020,
          "create_time": 1681196535.01,
          "status": "open",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31403.2",
          "tif": "gtc",
          "left": "10",
          "fill_price": "0",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    from websocket import create_connection
    
    ws = create_connection("wss://fx-ws.gateio.ws/v4/ws/usdt", header={"timeUnit": "microsecond"})
    

Order status notification example
    
    
    {
      "request_id": "request-id-2",
      "header": {
        "response_time": "1681196535985",
        "response_time_us": 1681196535985000,
        "time_us": 1681196535985456,
        "status": "200",
        "channel": "futures.order_status",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "result": {
          "id": 74046543,
          "user": 6790020,
          "create_time": 1681196535.01,
          "create_time_us": 1681196535010000,
          "status": "open",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31403.2",
          "tif": "gtc",
          "left": "10",
          "fill_price": "0",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

For an OMS 3.0 connection, request header `timeUnit: microsecond` adds microsecond fields alongside the original fields.
    
    
    conn, _, err := websocket.DefaultDialer.Dial(
    	"wss://fx-ws.gateio.ws/v4/ws/usdt",
    	http.Header{"timeUnit": []string{"microsecond"}},
    )
    

Order status notification example
    
    
    {
      "request_id": "request-id-2",
      "header": {
        "response_time": "1681196535985",
        "response_time_us": 1681196535985000,
        "time_us": 1681196535985456,
        "status": "200",
        "channel": "futures.order_status",
        "event": "api",
        "client_id": "::1-0x14002cfa0c0",
        "x_in_time": 1681985856667508,
        "x_out_time": 1681985856667598,
        "conn_id": "5e74253e9c793974",
        "conn_trace_id": "1bde5aaa0acf2f5f48edfd4392e1fa68",
        "trace_id": "e410abb5f74b4afc519e67920548838d"
      },
      "data": {
        "result": {
          "id": 74046543,
          "user": 6790020,
          "create_time": 1681196535.01,
          "create_time_us": 1681196535010000,
          "status": "open",
          "contract": "BTC_USDT",
          "size": "10",
          "price": "31403.2",
          "tif": "gtc",
          "left": "10",
          "fill_price": "0",
          "text": "t-my-custom-id",
          "tkfr": "0.0003",
          "mkfr": "0",
          "stp_id": 2,
          "stp_act": "cn",
          "amend_text": "-"
        }
      }
    }
    

Last Updated: 12/29/2026, 11:23:05 AM