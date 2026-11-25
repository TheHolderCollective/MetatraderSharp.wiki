## Quick Start Example 1
Using a default MT4 client:

```
﻿using MetatraderSharp.MetatraderClient;
using MetatraderSharp.MTsocketAPI.Responses.Common;

// setup default client which listens on MTsocketAPI default http port 81
MT4Client mtClient = new();

// check that client successfully connected to terminal
if (mtClient.ClientStatusIsError())
{
   // do something here if client status is error
   return;
}
else
{
   // get quote
   Quote quote = await mtClient.GetQuoteAsync("USDJPY");
   Console.WriteLine(quote);
}
```
## Quick Start Example 2

Using an MT5 client on http port 82:

```
using MetatraderSharp.MetatraderClient;
﻿using MetatraderSharp.MTsocketAPI.Responses.MT5;

// setup MT5 client to use http port 82
MT5Client mtClient = new("82");

// check that client successfully connected to terminal
if (mtClient.ClientStatusIsError())
{
   // do something here if client status is error
   return;
}
else
{
   string fromDate = "2025.01.26 21:15:00";
   string toDate = "2025.01.30 21:15:00";
   string countryCode = "US";
   string currency = "USD"; // this is optional

   // get calendar
   Calendar usCalendar = await mtClient.GetCalendarAsync(fromDate, toDate, countryCode, currency);

   Console.WriteLine($"Calendar events for {countryCode} from {fromDate} to {toDate}:");
   Console.WriteLine(usCalendar);
}
```