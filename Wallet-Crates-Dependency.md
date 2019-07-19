When adding new features for Grin Wallet, it's important to know about the existing dependencies, to avoid any possible cyclic package dependency error.

| Dependencies --> | grin_wallet<br />_api | grin_wallet<br />_config | grin_wallet<br />_controller | grin_wallet<br />_impls | grin_wallet<br />_libwallet |
|:-------------|:-------------|:-----|:-----|:-----|:-----|
| grin_wallet_api   |  |  | &#9745; |  |  |
| grin_wallet_config   | &#9745; |  | &#9745; | &#9745; | &#9745; |
| grin_wallet_controller   |  |  |  |  |  |
| grin_wallet_impls   | &#9745; |  | &#9745; |  |  |
| grin_wallet_libwallet   |  |  | &#9745; | &#9745; |  |
| grin_wallet_util   | &#9745; | &#9745; | &#9745; | &#9745; | &#9745; |






