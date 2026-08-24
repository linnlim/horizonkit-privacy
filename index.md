# HorizonKit Privacy Policy

**Effective date: August 24, 2026**

This privacy policy describes how HorizonKit ("the app," "we," "our") handles
information when you use it. HorizonKit is a Windows desktop app, published
by Linn Lim, that fetches historical stock price data and trains a small
forecasting model locally on your device.

## Information we collect

HorizonKit does not require an account, sign-in, or any personal information
to use. We do not ask you for your name, email address, location, or any
other identifying information, and the app has no analytics, telemetry, or
advertising of any kind.

The app does make outbound network requests as part of its normal operation:

- **Market data lookups.** When you enter a stock ticker, the app requests
  publicly available price data for that ticker from Yahoo Finance (via the
  open-source `yfinance` library). Only the ticker symbol and the date
  range/interval you select are sent — no information about you personally.
- **Update checks.** On startup, and whenever you manually request one, the
  app checks pypi.org to see whether a newer version of the `yfinance`
  library is available, and can install that update on your behalf.

As with any internet-connected application, these requests inherently
transmit standard technical information (such as your IP address) to the
receiving server, simply as part of how network communication works. Beyond
that, HorizonKit does not collect, store, or transmit any additional
information about you or your device.

## How we use information

We don't use your information for anything, because we don't collect any.
The data the app requests (stock prices, package version numbers) is used
solely, locally, on your own device, to display charts and train the
in-app forecasting model. Nothing you do in the app — tickers you look up,
settings you choose, forecasts you generate — is sent to us or stored
anywhere outside your own computer.

## Third-party services

HorizonKit relies on the following third-party services to function:

- **Yahoo Finance**, accessed via the `yfinance` open-source library, for
  historical and current market data.
- **PyPI (the Python Package Index)**, for checking and installing
  `yfinance` updates.

These services are operated independently of HorizonKit and are governed by
their own privacy policies:

- Yahoo Finance / Yahoo privacy policy: https://legal.yahoo.com/us/en/yahoo/privacy/index.html
- Python Software Foundation (PyPI) privacy policy: https://www.python.org/privacy/

## Data storage

Any data the app works with (price history, your chosen settings such as
ticker, timeframe, and forecast horizon) is kept only in memory or in local
files on your own device, for as long as the app is running or as needed to
remember your preferences between sessions. None of it is uploaded to us or
to any server we control, because we don't operate one.

## Children's privacy

HorizonKit is not directed at children, and we do not knowingly collect
information from anyone, including children. Since the app collects no
personal information from any user, this applies equally regardless of age.

## Changes to this policy

If this policy changes, we'll update the effective date above and revise
the version distributed with the app and/or posted wherever this policy is
hosted. Continued use of the app after a change constitutes acceptance of
the updated policy.

## Contact us

Questions about this policy or HorizonKit can be sent to:
**linnlim123@gmail.com**
