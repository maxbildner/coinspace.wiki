**Component Hierarchy:**
* ``Root``
  * ``App``
  * ``NavBar``
  * main components go here
  * ``Footer``

**Frontend Routes and components:** 
* ``/``
  * ``Splash``
* ``/login``
  * ``SessionForm``
* ``/signup``
  * ``SessionForm``
* ``/dashboard``
  * ``PortfolioValueGraph``
  * ``Watchlist``
  * ``PortfolioBreakdown``
  * ``Transactions``
* ``/price``
  * ``SearchBar``
  * ``CryptoList``
* ``/price/:crypto_id``
  * ``PriceGraph``
  * ``Cryptocurrency Details``
  * ``TransactionForm``