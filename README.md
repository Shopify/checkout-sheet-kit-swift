# Shopify Checkout Kit - Swift

> [!IMPORTANT]
> ## Maintenance notice
>
> Shopify has published V4 of Checkout Kit hosted in our new monorepo: [Shopify/checkout-kit](https://github.com/Shopify/checkout-kit), this will be the home for all future feature development.
>
> The Checkout Sheet Kit SDKs will begin a maintenance period beginning from now until the 1st May 2027.
> During this period we will continue to publish fixes for security and bugs that prevent checkout completion.
>
> As of 1st May, Shopify will no longer update the Checkout Sheet Kit V3 SDKs.
>
> Checkout Sheet Kit V3 will continue to be available in package managers beyond this date, and we will not intentionally disable existing installations, however future compatibility will no longer be guaranteed.
>
> This policy covers:
> - [Shopify/checkout-sheet-kit-swift](https://github.com/Shopify/checkout-sheet-kit-swift)
> - [Shopify/checkout-sheet-kit-android](https://github.com/Shopify/checkout-sheet-kit-android)
> - [Shopify/checkout-sheet-kit-react-native](https://github.com/Shopify/checkout-sheet-kit-react-native)
>
> To get started migrating see our migration guide: https://shopify.dev/docs/storefronts/mobile-next/checkout-kit/upgrade-to-v4 and if you run into any problems open an issue in Shopify/checkout-kit

<img width="3200" height="800" alt="gradients" src="https://github.com/user-attachments/assets/72813286-1bec-493b-b08a-6cc4ba23dbda" />

[![GitHub license](https://img.shields.io/badge/license-MIT-lightgrey.svg?style=flat)](https://github.com/Shopify/checkout-sheet-kit-swift/blob/main/LICENSE) [![Swift Package Manager compatible](https://img.shields.io/badge/Swift%20Package%20Manager-compatible-2ebb4e.svg?style=flat)](https://swift.org/package-manager/) [![GitHub Release](https://img.shields.io/github/release/shopify/checkout-sheet-kit-swift.svg?style=flat)]()

**Shopify Checkout Kit** is a Swift Package library that enables Swift apps to provide the world’s highest converting, customizable, one-page checkout within the app. The presented experience is a fully-featured checkout that preserves all of the store customizations: Checkout UI extensions, Functions, branding, and more. It also provides platform idiomatic defaults such as support for light and dark mode, and convenient developer APIs to embed, customize, and follow the lifecycle of the checkout experience. Check out our blog to [learn how and why we built the Checkout Kit](https://www.shopify.com/partners/blog/mobile-checkout-sdks-for-ios-and-android).

- [Requirements](#requirements)
- [Getting Started](#getting-started)
  - [Package.swift](#packageswift)
  - [Xcode](#xcode)
  - [CocoaPods (deprecated)](#cocoapods-deprecated)
- [Programmatic Usage](#programmatic-usage)
- [SwiftUI Usage](#swiftui-usage)
- [Configuration](#configuration)
  - [`colorScheme`](#colorscheme)
  - [`tintColor`](#tintcolor)
  - [`backgroundColor`](#backgroundcolor)
  - [`title`](#title)
  - [`closeButtonTintColor`](#closebuttontintcolor)
  - [SwiftUI Configuration](#swiftui-configuration)
- [Preloading](#preloading)
  - [Important considerations](#important-considerations)
  - [Flash Sales](#flash-sales)
  - [When to preload](#when-to-preload)
  - [Cache invalidation](#cache-invalidation)
  - [Lifecycle management for preloaded checkout](#lifecycle-management-for-preloaded-checkout)
  - [Additional considerations for preloaded checkout](#additional-considerations-for-preloaded-checkout)
- [Monitoring the lifecycle of a checkout session](#monitoring-the-lifecycle-of-a-checkout-session)
  - [Integrating with Web Pixels, monitoring behavioral data](#integrating-with-web-pixels-monitoring-behavioral-data)
- [Error handling](#error-handling)
  - [`CheckoutError`](#checkouterror)
- [Integrating identity \& customer accounts](#integrating-identity--customer-accounts)
  - [Cart: buyer bag, identity, and preferences](#cart-buyer-bag-identity-and-preferences)
  - [Multipass](#multipass)
  - [Shop Pay](#shop-pay)
  - [Customer Account API](#customer-account-api)
- [Offsite Payments](#offsite-payments)
- [Accelerated Checkouts](#accelerated-checkouts)
  - [Limitations](#limitations)
  - [Prerequisites](#prerequisites)
  - [Install the package](#install-the-package)
  - [Configure the integration](#configure-the-integration)
  - [Render accelerated checkout buttons](#render-accelerated-checkout-buttons)
    - [Customize wallet options](#customize-wallet-options)
    - [Modify the Apple Pay button label](#modify-the-apple-pay-button-label)
    - [Customize the Apple Pay button style](#customize-the-apple-pay-button-style)
    - [Customize button corners](#customize-button-corners)
  - [Handle loading, errors, and lifecycle events](#handle-loading-errors-and-lifecycle-events)
  - [Troubleshooting](#troubleshooting)
- [Explore the sample apps](#explore-the-sample-apps)
- [Contributing](#contributing)
- [License](#license)

## Requirements

- Swift 5.7+
- iOS 13.0+ for Checkout Sheet, iOS 16+ for Accelerated Checkouts

## Getting Started

The SDK is an open-source [Swift Package library](https://www.swift.org/package-manager/). As a quick start, see [sample projects](Samples/README.md) or use one of the following ways to integrate the SDK into your project:

### Package.swift

```swift
dependencies: [
  .package(url: "https://github.com/Shopify/checkout-sheet-kit-swift", from: "3")
]
```

### Xcode

1. Open your Xcode project
2. Navigate to `File` > `Add Package Dependencies...`
3. Enter `https://github.com/Shopify/checkout-sheet-kit-swift` into the search box
4. Click `Add Package`

For more details on managing Swift Package dependencies in Xcode, please see [Apple's documentation](https://developer.apple.com/documentation/xcode/adding-package-dependencies-to-your-app).

### CocoaPods (deprecated)

> [!NOTE]
> CocoaPods Trunk became read-only on December 2, 2026. Versions `<= 3.9.3` remain available on Trunk for existing integrations, but new releases require Swift Package Manager (`Package.swift` or Xcode above).

```ruby
pod "ShopifyCheckoutSheetKit", "~> 3"
```

## Programmatic Usage

Once the SDK has been added as a dependency, you can import the library:

```swift
import ShopifyCheckoutSheetKit
```

To present a checkout to the buyer, your application must first obtain a checkout URL. The most common way is to use the [Storefront GraphQL API](https://shopify.dev/docs/api/storefront) to assemble a cart (via `cartCreate` and related update mutations) and load the [`checkoutUrl`](https://shopify.dev/docs/api/storefront/2023-10/objects/Cart#field-cart-checkouturl). Alternatively, a [cart permalink](https://help.shopify.com/en/manual/products/details/cart-permalink) can be provided. You can use any GraphQL client to obtain a checkout URL and we recommend Shopify's [Mobile Buy SDK for iOS](https://github.com/Shopify/mobile-buy-sdk-ios) to simplify the development workflow:

```swift
import Buy

let client = Graph.Client(
  shopDomain: "yourshop.myshopify.com",
  apiKey: "<storefront access token>"
)

let query = Storefront.buildQuery { $0
  .cart(id: "myCartId") { $0
    .checkoutUrl()
  }
}

let task = client.queryGraphWith(query) { response, error in
  let checkoutURL = response?.cart.checkoutUrl
}
task.resume()
```

The `checkoutURL` object is a standard web checkout URL that can be opened in any browser. To present a native checkout sheet in your application, provide the `checkoutURL` alongside optional runtime configuration settings to the `present(checkout:)` function provided by the SDK:

```swift
import UIKit
import ShopifyCheckoutSheetKit

class MyViewController: UIViewController {
  func presentCheckout() {
    let checkoutURL: URL = // from cart object
    ShopifyCheckoutSheetKit.present(checkout: checkoutURL, from: self, delegate: self)
  }
}
```

## SwiftUI Usage

```swift
import SwiftUI
import ShopifyCheckoutSheetKit

struct ContentView: View {
  @State var isPresented = false
  @State var checkoutURL: URL?

  var body: some View {
    Button("Checkout") {
      isPresented = true
    }
    .sheet(isPresented: $isPresented) {
      if let url = checkoutURL {
        CheckoutSheet(url: url)
           /// Configuration
           .title("Checkout")
           .colorScheme(.automatic)
           .tintColor(.blue)
           .backgroundColor(.white)
           .closeButtonTintColor(.red)

           /// Lifecycle events
           .onCancel {
             isPresented = false
           }
           .onComplete { event in
             handleCompletedEvent(event)
           }
           .onFail { error in
             handleError(error)
           }
           .onPixelEvent { event in
             handlePixelEvent(event)
           }
           .onLinkClick { url in
              if UIApplication.shared.canOpenURL(url) {
                UIApplication.shared.open(url)
              }
           }
           .edgesIgnoringSafeArea(.all)
      }
    }
  }
}
```

> [!TIP]
> To help optimize and deliver the best experience, the SDK also provides a [preloading API](#preloading) which can be used to initialize the checkout session ahead of time.

## Configuration

The SDK provides a way to customize the presented checkout experience via the `ShopifyCheckoutSheetKit.configuration` object.

### `colorScheme`

By default, the SDK will match the user's device color appearance. This behavior can be customized via the `colorScheme` property:

```swift
// [Default] Automatically toggle idiomatic light and dark themes based on device preference (`UITraitCollection`)
ShopifyCheckoutSheetKit.configuration.colorScheme = .automatic

// Force idiomatic light color scheme
ShopifyCheckoutSheetKit.configuration.colorScheme = .light

// Force idiomatic dark color scheme
ShopifyCheckoutSheetKit.configuration.colorScheme = .dark

// Force web theme, as rendered by a mobile browser
ShopifyCheckoutSheetKit.configuration.colorScheme = .web
```

### `tintColor`

If the checkout session is not ready and being initialized, a progress bar is shown and can be customized via the `tintColor` property:

```swift
// Use a custom UI color
ShopifyCheckoutSheetKit.configuration.tintColor = UIColor(red: 0.09, green: 0.45, blue: 0.69, alpha: 1.00)

// Use a system color
ShopifyCheckoutSheetKit.configuration.tintColor = .systemBlue
```

_Note: use preloading to optimize and deliver an instant buyer experience._

### `backgroundColor`

While the checkout session is being initialized, the background color of the view can be customized via the `backgroundColor` property:

```swift
// Use a custom UI color
ShopifyCheckoutSheetKit.configuration.backgroundColor = UIColor(red: 0.09, green: 0.45, blue: 0.69, alpha: 1.00)

// Use a system color
ShopifyCheckoutSheetKit.configuration.backgroundColor = .systemBackground
```

### `title`

By default, the Checkout Kit will look for a `shopify_checkout_sheet_title` key in a `Localizable.xcstrings` file to set the sheet title, otherwise it will fallback to "Checkout" across all locales.

The title of the sheet can be customized by either setting a value for the `shopify_checkout_sheet_title` key in the `Localizable.xcstrings` file for your application or by configuring the `title` property of the `ShopifyCheckoutSheetKit.configuration` object manually.

```swift
// Hardcoded title, applicable to all languages
ShopifyCheckoutSheetKit.configuration.title = "Custom title"
```

Here is an example of a `Localizable.xcstrings` containing translations for 2 locales - `en` and `fr`.

```json
{
  "sourceLanguage": "en",
  "strings": {
    "shopify_checkout_sheet_title": {
      "extractionState": "manual",
      "localizations": {
        "en": {
          "stringUnit": {
            "state": "translated",
            "value": "Checkout"
          }
        },
        "fr": {
          "stringUnit": {
            "state": "translated",
            "value": "Caisse"
          }
        }
      }
    }
  }
}
```

### `closeButtonTintColor`

The color of the close button in the navigation bar can be customized via the `closeButtonTintColor` property. When set to a custom color, the close button will use a custom SF Symbol (`xmark.circle.fill`) with the specified tint color. When set to `nil` (default), the standard system close button appearance is used.

```swift
// Use a custom UI color
ShopifyCheckoutSheetKit.configuration.closeButtonTintColor = UIColor(red: 0.09, green: 0.45, blue: 0.69, alpha: 1.00)

// Use a system color
ShopifyCheckoutSheetKit.configuration.closeButtonTintColor = .systemRed
```

### SwiftUI Configuration

Similarly, configuration modifiers are available to set the configuration of your checkout when using SwiftUI:

```swift
CheckoutSheet(checkout: checkoutURL)
  .title("Checkout")
  .colorScheme(.automatic)
  .tintColor(.blue)
  .backgroundColor(.black)
  .closeButtonTintColor(.red)
```

> [!NOTE]
> Note that if the values of your SwiftUI configuration are **variable** and you are using `preload()`,
> you will need to call `preload()` each time your variables change to ensure that the checkout cache
> has been invalidated, for checkout to be loaded with the new configuration.

## Preloading

Initializing a checkout session requires communicating with Shopify servers, thus depending on the network quality and bandwidth available to the buyer can result in undesirable waiting time for the buyer. To help optimize and deliver the best experience, the SDK provides a `preloading` "hint" that allows developers to signal that the checkout session should be initialized in the background, ahead of time.

Preloading is an advanced feature that can be toggled via a runtime flag:

```swift
ShopifyCheckoutSheetKit.configure {
  $0.preloading.enabled = false // defaults to true
}
```

Once enabled, preloading a checkout is as simple as calling
`preload(checkoutUrl)` with a valid `checkoutUrl`.

```swift
ShopifyCheckoutSheetKit.preload(checkout: checkoutURL)
```

Setting enabled to `false` will cause all calls to the `preload` function to be ignored. This allows the application to selectively toggle preloading behavior as a remote feature flag or dynamically in response to client conditions — e.g. when data saver functionality is enabled by the user.

```swift
ShopifyCheckoutSheetKit.preloading.enabled = false
ShopifyCheckoutSheetKit.preload(checkout: checkoutURL) // no-op
```

### Important considerations

1. Initiating preload results in background network requests and additional
   CPU/memory utilization for the client, and should be used when there is a
   high likelihood that the buyer will soon request to checkout—e.g. when the
   buyer navigates to the cart overview or a similar app-specific experience.
2. A preloaded checkout session reflects the cart contents at the time when
   `preload` is called. If the cart is updated after `preload` is called, the
   application needs to call `preload` again to reflect the updated checkout
   session.
3. Calling `preload(checkoutUrl)` is a hint, **not a guarantee**: the library
   may debounce or ignore calls to this API depending on various conditions; the
   preload may not complete before `present(checkoutUrl)` is called, in which
   case the buyer may still see a spinner while the checkout session is
   finalized.

### Flash Sales

It is important to note that during Flash Sales or periods of high amounts of traffic, buyers may be entered into a queue system.

**Calls to preload which result in a buyer being enqueued will be rejected.** This means that a buyer will never enter the queue without their knowledge.

### When to preload

Calling `preload()` each time an item is added to a buyer's cart can put significant strain on Shopify systems, which in return can result in rejected requests. Rejected requests will not result in a visual error shown to users, but will degrade the experience since they will need to load checkout from scratch.

Instead, a better approach is to call `preload()` when you have a strong enough signal that the buyer intends to check out. In some cases this might mean a buyer has navigated to a "cart" screen.

### Cache invalidation

Should you wish to manually clear the preload cache, there is a `ShopifyCheckoutSheetKit.invalidate()` helper function to do so.

### Lifecycle management for preloaded checkout

Preloading renders a checkout in a background webview, which is brought to foreground when `ShopifyCheckoutSheetKit.present()` is called. The content of preloaded checkout reflects the state of the cart when `preload()` was initially called. If the cart is mutated after `preload()` is called, the application is responsible for invalidating the preloaded checkout to ensure that up-to-date checkout content is displayed to the buyer:

1. To update preloaded contents: call `preload()` once again
2. To invalidate/disable preloaded content: toggle `ShopifyCheckoutSheetKit.preloading.enabled`

The library will automatically invalidate/abort preload under following conditions:

- Request results in network error or non 2XX server response code
- The checkout has successfully completed, as indicated by the server response
- When `ShopifyCheckoutSheetKit.Configuration` object is updated by the application (e.g., theming changes)

A preloaded checkout _is not_ automatically invalidated when checkout sheet is closed. For example, if a buyer loads the checkout and then exits, the preloaded checkout is retained and should be updated when cart contents change.

### Additional considerations for preloaded checkout

1. Preloading is a hint, not a guarantee: the library may debounce or ignore calls depending on various conditions; the preload may not complete before `present(checkout:)` is called, in which case the buyer may still see a progress bar while the checkout session is finalized.
1. Preloading results in background network requests and additional CPU/memory utilization for the client and should be used responsibly. For example, conditionally based on state of the client and when there is a high likelihood that the buyer will soon request to checkout.

## Monitoring the lifecycle of a checkout session

You can use the `ShopifyCheckoutSheetKitDelegate` protocol to register callbacks for key lifecycle events during the checkout session:

```swift
extension MyViewController: ShopifyCheckoutSheetKitDelegate {
  func checkoutDidComplete(event: CheckoutCompletedEvent) {
    // Called when the checkout was completed successfully by the buyer.
    // Use this to update UI, reset cart state, etc.
  }

  func checkoutDidCancel() {
    // Called when the checkout was canceled by the buyer.
    // Use this to call `dismiss(animated:)`, etc.
  }

  func checkoutDidFail(error: CheckoutError) {
    // Called when the checkout encountered an error and has been aborted. The callback
    // provides a `CheckoutError` enum, with one of the following values:
    // Internal error: exception within the Checkout SDK code
    // You can inspect and log the Erorr and stacktrace to identify the problem.
    case sdkError(underlying: Swift.Error)

    // Issued when the provided checkout URL results in an error related to shop configuration.
    // Note: The SDK only supports stores migrated for extensibility.
    case configurationError(message: String)

    // Unavailable error: checkout cannot be initiated or completed, e.g. due to network or server-side error
    // The provided message describes the error and may be logged and presented to the buyer.
    case checkoutUnavailable(message: String)

    // Expired error: checkout session associated with provided checkoutURL is no longer available.
    // The provided message describes the error and may be logged and presented to the buyer.
    case checkoutExpired(message: String)
  }

  func checkoutDidClickLink(url: URL) {
    // Called when the buyer clicks a link within the checkout experience:
    //  - email address (`mailto:`),
    //  - telephone number (`tel:`),
    //  - web (`http:`)
    // and is being directed outside the application.
  }

  // Issued when the Checkout has emit a standard or custom Web Pixel event.
  // Note that the event must be handled by the consuming app, and will not be sent from inside the checkout.
  // See below for more information.
  func checkoutDidEmitWebPixelEvent(event: PixelEvent) {
    switch event {
      case .standardEvent(let standardEvent):
        recordAnalyticsEvent(standardEvent)
      case .customEvent(let customEvent):
        recordAnalyticsEvent(customEvent)
    }
  }
}
```

### Integrating with Web Pixels, monitoring behavioral data

App developers can use [lifecycle events](#monitoring-the-lifecycle-of-a-checkout-session) to monitor and log the status of a checkout session.

For behavioural monitoring, Checkout Web Pixel [standard](https://shopify.dev/docs/api/web-pixels-api/standard-events) and [custom](https://shopify.dev/docs/api/web-pixels-api/emitting-data) events will be relayed back to your application through the `checkoutDidEmitWebPixelEvent` delegate hook. App developers should only subscribe to pixel events if they have proper levels of consent from merchants/buyers and are responsible for adherence to Apple's privacy policy and local regulations like GDPR and ePrivacy directive before disseminating these events to first-party and third-party systems.

Here's how you might intercept these events:

```swift
class MyViewController: UIViewController {
  private func sendEventToAnalytics(event: StandardEvent) {
    // Send standard event to third-party providers
  }

  private func sendEventToAnalytics(event: CustomEvent) {
    // Send custom event to third-party providers
  }

  private func recordAnalyticsEvent(standardEvent: StandardEvent) {
    if hasPermissionToCaptureEvents() {
      sendEventToAnalytics(event: standardEvent)
    }
  }

  private func recordAnalyticsEvent(customEvent: CustomEvent) {
    if hasPermissionToCaptureEvents() {
      sendEventToAnalytics(event: CustomEvent)
    }
  }
}

extension MyViewController: ShopifyCheckoutSheetKitDelegate {
  func checkoutDidEmitWebPixelEvent(event: PixelEvent) {
    switch event {
      case .standardEvent(let standardEvent):
        recordAnalyticsEvent(standardEvent: standardEvent)
      case .customEvent(let customEvent):
        recordAnalyticsEvent(customEvent: customEvent)
    }
  }
}
```

> [!NOTE]
> You may need to augment these events with customer/session information derived from app state.
> The `customData` attribute of CustomPixelEvent can take on any shape. As such, this attribute will be returned as a String. Client applications should define a custom data type and deserialize the `customData` string into that type.

## Error handling

In the event of a checkout error occurring, the Checkout Kit _may_ attempt a retry to recover from the error. Recovery will happen in the background by discarding the failed webview and creating a new "recovery" instance. Recovery will be attempted in the following scenarios:

- The webview receives a response with a 5XX status code
- An internal SDK error is emitted

There are some caveats to note when this scenario occurs:

1. The checkout experience may look different to buyers. Though the sheet kit will attempt to load any checkout customizations for the storefront, there is no guarantee they will show in recovery mode.
2. The `checkoutDidComplete(event:)` will be emitted with partial data. Invocations will only receive the order ID via `event.orderDetails.id`.
3. `checkoutDidEmitWebPixelEvent` lifecycle methods will **not** be emitted.

Should you wish to opt-out of this fallback experience entirely, you can do so by adding a `shouldRecoverFromError(error:)` method to your delegate controller. Errors given to the `checkoutDidFail(error:)` lifecycle method, will contain an `isRecoverable` property by default indicating whether the request should be retried or not.

```swift
func shouldRecoverFromError(error: CheckoutError) {
  return error.isRecoverable // default
}
```

### `CheckoutError`

| Type                                                            | Description                                | Recommendation                                                                              |
| --------------------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------- |
| `.checkoutUnavailable(message: "Forbidden")`                    | Access to checkout is forbidden.           | This error is unrecoverable.                                                                |
| `.checkoutUnavailable(message: "Internal Server Error")`        | An internal server error occurred.         | This error will be ephemeral. Try again shortly.                                            |
| `.checkoutUnavailable(message: "Storefront password required")` | Access to checkout is password restricted. | We are working on ways to enable the Checkout Kit for usage with password protected stores. |
| `.checkoutExpired(message: "Checkout already completed")`       | The checkout has already been completed    | If this is incorrect, create a new cart and open a new checkout URL.                        |
| `.checkoutExpired(message: "Cart is empty")`                    | The cart session has expired.              | Create a new cart and open a new checkout URL.                                              |
| `.sdkError(underlying:)`                                        | An error was thrown internally.            | Please open an issue in this repo with as much detail as possible. URL.                     |

## Integrating identity & customer accounts

Buyer-aware checkout experience reduces friction and increases conversion. Depending on the context of the buyer (guest or signed-in), knowledge of buyer preferences, or account/identity system, the application can use one of the following methods to initialize a personalized and contextualized buyer experience.

### Cart: buyer bag, identity, and preferences

In addition to specifying the line items, the Cart can include buyer identity (name, email, address, etc.), and delivery and payment preferences: see [guide](https://shopify.dev/docs/custom-storefronts/building-with-the-storefront-api/cart/manage). Included information will be used to present pre-filled and pre-selected choices to the buyer within checkout.

### Multipass

[Shopify Plus](https://help.shopify.com/en/manual/intro-to-shopify/pricing-plans/plans-features/shopify-plus-plan) merchants using [Classic Customer Accounts](https://help.shopify.com/en/manual/customers/customer-accounts/classic-customer-accounts) can use [Multipass](https://shopify.dev/docs/api/multipass) ([API documentation](https://shopify.dev/docs/api/multipass)) to integrate an external identity system and initialize a buyer-aware checkout session.

```json
{
  "email": "<Customer's email address>",
  "created_at": "<Current timestamp in ISO8601 encoding>",
  "remote_ip": "<Client IP address>",
  "return_to": "<Checkout URL obtained from Storefront API>"
}
```

1. Follow the [Multipass documentation](https://shopify.dev/docs/api/multipass) to create a Multipass URL and set `return_to` to be the obtained `checkoutUrl`
2. Provide the Multipass URL to `present(checkout:)`

> [!IMPORTANT]
> The above JSON omits useful customer attributes that should be provided where possible and encryption and signing should be done server-side to ensure Multipass keys are kept secret.

> [!NOTE]
> Multipass errors are not "recoverable" (See [Error Handling](#error-handling)) due to their one-time nature. Failed requests containing multipass URLs
> will require re-generating new tokens.

### Shop Pay

To initialize accelerated Shop Pay checkout, the cart can set a [walletPreference](https://shopify.dev/docs/api/storefront/latest/mutations/cartBuyerIdentityUpdate#field-cartbuyeridentityinput-walletpreferences) to 'shop_pay'. The sign-in state of the buyer is app-local. The buyer will be prompted to sign in to their Shop account on their first checkout, and their sign-in state will be remembered for future checkout sessions.

### Customer Account API

The Customer Account API allows you to authenticate buyers and provide a personalized checkout experience.
For detailed implementation instructions, see our [Customer Account API Authentication Guide](https://shopify.dev/docs/storefronts/headless/mobile-apps/checkout-sheet-kit/authenticate-checkouts).

## Offsite Payments

Certain payment providers finalize transactions by redirecting customers to external banking apps. To enhance the user experience for your buyers, you can set up your storefront to support Universal Links on iOS, allowing customers to be redirected back to your app once the payment is completed.

See the [Universal Links guide](https://github.com/Shopify/checkout-sheet-kit-swift/blob/main/documentation/universal_links.md) for information on how to get started with adding support for Offsite Payments in your app.

It is crucial for your app to be configured to handle URL clicks during the checkout process effectively. By default, the kit includes the following delegate method to manage these interactions. This code ensures that external links, such as HTTPS and deep links, are opened correctly by iOS.

```swift
public func checkoutDidClickLink(url: URL) {
  if UIApplication.shared.canOpenURL(url) {
    UIApplication.shared.open(url)
  }
}
```

## Accelerated Checkouts

Accelerated checkout buttons surface Apple Pay and Shop Pay options earlier in the buyer journey so more orders complete without leaving your app. For an end-to-end walkthrough see the [`ShopifyAcceleratedCheckoutsApp` sample](Samples/ShopifyAcceleratedCheckoutsApp).

### Limitations

Buyers can’t select store pickup or a pickup point in Checkout Kit’s Apple Pay sheet. If an item in the cart is available only for pickup, or the buyer selects pickup in your app, hide Apple Pay and keep Shop Pay visible. See [how to choose which wallets to show](#customize-wallet-options). If the buyer needs to select a pickup location, [open the full checkout sheet](#programmatic-usage).

### Prerequisites

- iOS 16 or later
- The `write_cart_wallet_payments` access scope ([request access](https://www.appsheet.com/start/1ff317b6-2da1-4f39-b041-c01cfada6098))
- Apple Pay payment processing certificates ([setup guide](https://shopify.dev/docs/storefronts/mobile/create-apple-payment-processing-certificates))
- A device configured for Apple Pay ([Apple setup instructions](https://developer.apple.com/documentation/passkit/setting-up-apple-pay))

### Install the package

Update your package manifest to import `ShopifyAcceleratedCheckouts` alongside `ShopifyCheckoutSheetKit`.

```swift
dependencies: [
  .package(url: "https://github.com/Shopify/checkout-sheet-kit-swift", from: "3.9.2")
]
```

Then add the product to your target dependencies:

```swift
.target(
    name: "YourApp",
    dependencies: ["ShopifyAcceleratedCheckouts"]
)
```

### Configure the integration

Create a configuration object that connects the accelerated checkout buttons to your storefront. Provide the domain, Storefront API access token, and optionally the current customer.

```swift
import ShopifyAcceleratedCheckouts

// For authenticated customers (logged in with Shopify account)
let configuration = ShopifyAcceleratedCheckouts.Configuration(
    storefrontDomain: "your-shop.myshopify.com",
    storefrontAccessToken: "your-storefront-access-token",
    customer: ShopifyAcceleratedCheckouts.Customer(
        customerAccessToken: "customer-access-token"
    )
)

// For guest customers (or explicit contact override)
let configuration = ShopifyAcceleratedCheckouts.Configuration(
    storefrontDomain: "your-shop.myshopify.com",
    storefrontAccessToken: "your-storefront-access-token",
    customer: ShopifyAcceleratedCheckouts.Customer(
        email: "customer@example.com",
        phoneNumber: "0123456789"
    )
)
```

> [!WARNING]
> Do not provide both `customerAccessToken` and `email`/`phoneNumber` together. For authenticated customers, email and phone are fetched automatically from the Shopify account.

> [!TIP]
> Pass `nil` for `customer` when the buyer is anonymous, and update the configuration later when their details are known.

> [!NOTE]
> When using the cart ID flow, if customer contact information exists in both `config.customer` and the cart's `buyerIdentity`, the `config.customer` values take precedence.

Configure Apple Pay with your merchant identifier, required contact fields, and any shipping restrictions.

```swift
let applePayConfig = ShopifyAcceleratedCheckouts.ApplePayConfiguration(
    merchantIdentifier: "merchant.com.yourcompany",
    contactFields: [.email, .phone]
)
```

Use the `contactFields` parameter to request specific details from the buyer's Apple Pay sheet. Provide any
combination of `.email` and `.phone`. If you omit the parameter (or pass an empty array), Apple Pay still prompts for an
email address unless it already has one for the buyer (for example, when you supply `customer.email`).

```swift
// Require only an email address
let applePayConfig = ShopifyAcceleratedCheckouts.ApplePayConfiguration(
    merchantIdentifier: "merchant.com.yourcompany",
    contactFields: [.email]
)

// Require only a phone number
let applePayConfig = ShopifyAcceleratedCheckouts.ApplePayConfiguration(
    merchantIdentifier: "merchant.com.yourcompany",
    contactFields: [.phone]
)

// Default behaviour: Apple Pay prompts for email unless it already has one
let applePayConfig = ShopifyAcceleratedCheckouts.ApplePayConfiguration(
    merchantIdentifier: "merchant.com.yourcompany"
)
```

If you need to limit shipping destinations, pass ISO 3166-1 alpha-2 country codes to `supportedShippingCountries`.
Leave the parameter as `nil` (the default) to accept all countries and only restrict shipping when Apple Pay cannot
technically support a destination.

```swift
// Allow shipping to the United States and Canada only
let applePayConfig = ShopifyAcceleratedCheckouts.ApplePayConfiguration(
    merchantIdentifier: "merchant.com.yourcompany",
    contactFields: [.email, .phone],
    supportedShippingCountries: ["US", "CA"]
)
```

Inject both configuration objects into your SwiftUI hierarchy so every `AcceleratedCheckoutButtons` instance can read them:

```swift
@main
struct MyApp: App {
    let configuration = ShopifyAcceleratedCheckouts.Configuration(...)
    let applePayConfig = ShopifyAcceleratedCheckouts.ApplePayConfiguration(...)

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(configuration)
                .environmentObject(applePayConfig)
        }
    }
}
```

If you are building a UIKit surface, wrap the SwiftUI buttons with a `UIHostingController` and provide the same environment objects before adding the view to your hierarchy.

### Render accelerated checkout buttons

Use `AcceleratedCheckoutButtons` to attach accelerated checkout calls-to-action to product or cart surfaces once you have a valid cart ID or product variant ID from the Storefront API. Guard the component with `#available(iOS 16.0, *)` if your app still supports older OS versions.

```swift
if #available(iOS 16.0, *) {
    AcceleratedCheckoutButtons(cartID: cartID)
        .wallets([.shopPay, .applePay])
}
```

#### Customize wallet options

Accelerated checkout buttons display every available wallet by default. Use `.wallets(_:)` to show a subset or adjust the
order shoppers see them in.

```swift
// Display only Shop Pay
AcceleratedCheckoutButtons(cartID: cartID)
    .wallets([.shopPay])

// Display Shop Pay first, then Apple Pay
AcceleratedCheckoutButtons(cartID: cartID)
    .wallets([.shopPay, .applePay])
```

If your app offers pickup, show only Shop Pay when the cart contains a pickup-only item or the buyer has selected pickup. For other carts, the example shows both Apple Pay and Shop Pay.

```swift
AcceleratedCheckoutButtons(cartID: cartID)
  .wallets(cartRequiresPickup || buyerSelectedPickup ? [.shopPay] : [.shopPay, .applePay])
```

#### Modify the Apple Pay button type

Use `.applePayButtonType(_:)` to set the native PassKit `PKPaymentButtonType`. The default is `.plain`. Import `PassKit` wherever you reference `PKPaymentButtonType` or `PKPaymentButtonStyle` values directly.

```swift
import PassKit

AcceleratedCheckoutButtons(cartID: cartID)
    .applePayButtonType(.buy)
```

The previous `.applePayLabel(_:)` modifier is deprecated and remains patched backwards-compatible in 3.8.1 through a compatibility shim. Prefer `.applePayButtonType(_:)` for new code because it uses native PassKit values directly, is the planned stable API for V4, and avoids depending on SwiftUI wrapper internals. See [issue #566](https://github.com/Shopify/checkout-sheet-kit-swift/issues/566) for the iOS 18 runtime crash context when building with the iOS 26 SDK.

#### Customize the Apple Pay button style

Use `.applePayButtonStyle(_:)` to set the native PassKit `PKPaymentButtonStyle`. The default is `.automatic`, which adapts to the current appearance (light/dark mode).

```swift
AcceleratedCheckoutButtons(cartID: cartID)
    .applePayButtonStyle(.whiteOutline)
```

The previous `.applePayStyle(_:)` modifier is deprecated and remains patched backwards-compatible in 3.8.1 through a compatibility shim. Prefer `.applePayButtonStyle(_:)` for new code because it uses native PassKit values directly, is the planned stable API for V4, and avoids depending on SwiftUI wrapper internals. See [issue #566](https://github.com/Shopify/checkout-sheet-kit-swift/issues/566) for the iOS 18 runtime crash context when building with the iOS 26 SDK.

#### Customize button corners

The `.cornerRadius(_:)` modifier lets you match the buttons to other calls-to-action in your app. Buttons default to an
8 pt radius.

```swift
// Pill-shaped buttons
AcceleratedCheckoutButtons(cartID: cartID)
    .cornerRadius(16)

// Square buttons
AcceleratedCheckoutButtons(cartID: cartID)
    .cornerRadius(0)
```

For custom layouts, compose the buttons inside your own SwiftUI view and reuse that view across surfaces.

### Handle loading, errors, and lifecycle events

Listen for render state changes so you can display matching loading or error UI and only show the buttons when they are ready.

```swift
@State private var renderState: RenderState = .loading

var body: some View {
    if case .loading = renderState {
        ProgressView()
    }

    if case .error = renderState {
        ErrorStateView()
    }

    AcceleratedCheckoutButtons(cartID: cartID)
        .onRenderStateChange { state in
            renderState = state
        }
}
```

Attach lifecycle handlers to respond when buyers finish, cancel, or encounter an error. Clearing the cart after a successful accelerated checkout prevents reuse of an expired cart ID.

```swift
AcceleratedCheckoutButtons(cartID: cartID)
    .onComplete { _ in
        cartManager.clearCart()
    }
    .onFail { error in
        logger.error("Accelerated checkout failed: \(error)")
    }
    .onCancel {
        analytics.track(.acceleratedCheckoutCancelled)
    }
    .onWebPixelEvent { event in
        analytics.track(event)
    }
    .onClickLink { url in
        UIApplication.shared.open(url)
    }
```

### Troubleshooting

- Increase verbosity during development with `ShopifyAcceleratedCheckouts.logLevel = .all` and `ShopifyCheckoutSheetKit.configuration.logLevel = .all`.
- If the Apple Pay sheet dismisses immediately, verify your merchant ID configuration in the Apple Developer portal and Xcode signing settings.

---

## Explore the sample apps

See the [Samples](Samples) directory for a handful of sample iOS applications and a guide to get started.

## Contributing

We welcome code contributions, feature requests, and reporting of issues. Please see [guidelines and instructions](.github/CONTRIBUTING.md).

## License

Shopify's Checkout Kit is provided under an [MIT License](LICENSE).
