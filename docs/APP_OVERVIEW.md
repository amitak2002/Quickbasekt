# QuickBasket: App Overview

QuickBasket is a grocery shopping app for Android and iOS, built with Expo SDK 54, React Native 0.81 and TypeScript.

**Current state:** the screens and navigation work from start to finish, but most of the data is mocked. The app calls one backend endpoint (guest session). Login, products, orders and payments are all simulated on the device, and **no payment gateway is integrated**.

_Last checked against the code: 19 December 2026._

## 1. User flow

```
Splash (2.5 s)
  └─> Location: GPS, manual search or skip
        └─> Home (tabs: Home, Categories, Orders, Cart, Profile)
              └─> Product list ─> Product detail ─> Cart
                    └─> Login, if not signed in (OTP or Google)
                          └─> Checkout ─> Order success ─> Order status ─> Invoice
```

- **Splash** goes straight to Home only if a location is saved and GPS permission is off. Otherwise it opens the Location screen.
- **Login** is only required at checkout. Guests can browse and fill a cart.
- **Invoice** appears once an order reaches "Delivered".

Routes are defined in [AppNavigator.tsx](../src/navigation/AppNavigator.tsx) and [TabNavigator.tsx](../src/navigation/TabNavigator.tsx).

## 2. Features

| Feature | Status | How it works today |
|---|---|---|
| Guest session | Real | Token is requested on first launch and kept in SecureStore |
| GPS location | Real | Device GPS plus reverse geocoding |
| Manual address search | Real | OpenStreetMap search, starts after 3 characters |
| Invoice PDF | Real | Created on the device; view, share or download |
| Profile photo | Real | Picked from the gallery, not uploaded |
| English and Hindi | Real | Switched from Home; resets to English on restart |
| Dark mode | Real | Follows the system theme; needs `"userInterfaceStyle": "automatic"` in `app.json` |
| Products, categories, banners | Mock | 37 products and 8 categories in [mockData.ts](../src/data/mockData.ts) |
| Search, filter, sort | Mock data | Runs on the device over the mock products |
| Cart | On device | Kept in memory only |
| Phone OTP login | Mock | No SMS is sent; the code is always `123456` |
| Google login | Mock | Signs in a fixed "Mock Google User" |
| Checkout and payment | Mock | See section 5 |
| Order tracking | Mock | Status moves one step every 15 seconds |
| Wishlist | Not built | The heart icon toggles but saves nothing |
| Settings, Help, Support | Not built | Buttons do nothing |
| Push notifications | Not built | Package installed but unused |

## 3. APIs

### QuickBasket backend

The base URL comes from `EXPO_PUBLIC_API_URL` in `.env`. Requests go through [client.ts](../src/services/api/client.ts) with a 15-second timeout.

| Endpoint | Purpose | Used by the app? |
|---|---|---|
| `POST /guest/session` | Create a guest session | **Yes**, at startup when no token is saved |
| `POST /auth/otp/send` | Send a login OTP | No, written but never called |
| `GET /home` | Banners, categories and products | No, written but never called |

Headers added to each request:

- `sessionToken`: the guest token.
- `Authorization: Bearer <userToken>`: only if a `userToken` is saved. Nothing saves one yet because login is mocked.

A `401` response is only logged. There is no token refresh or automatic logout.

### Public services

| Service | Purpose |
|---|---|
| OpenStreetMap Nominatim | Manual address search |
| Unsplash | Sub-category images |

## 4. Third-party SDKs

| Package | Used for |
|---|---|
| React Navigation | Stack and tab navigation |
| axios | Backend requests |
| expo-secure-store | Session token |
| AsyncStorage | Saved location and invoice folder |
| expo-location | GPS, permission and reverse geocoding |
| expo-image-picker | Profile photo |
| expo-print, expo-sharing, expo-file-system, expo-intent-launcher | Create, share, save and open the invoice PDF |
| i18next, react-i18next | Translations |
| EAS Build | App builds, configured in [eas.json](../eas.json) |

- **Installed but unused:** `expo-notifications`, `expo-media-library`.
- **Not integrated:** payment gateway, Google Sign-In, SMS provider, maps, analytics, crash reporting. `EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID` is in `.env`, but no code reads it.

## 5. Payment flow

### What happens today

1. The user picks an address and a payment method in [CheckoutScreen.tsx](../src/screens/Checkout/CheckoutScreen.tsx).
2. The app checks the format of the details:

   | Method | Check |
   |---|---|
   | Cash on Delivery | None |
   | Debit or credit card | 16-digit number, `MM/YY` expiry, 3-digit CVV |
   | UPI | Contains `@` |
   | Net banking | None; shows a redirect message but doesn't redirect |

3. The app waits 2 seconds to simulate processing.
4. It creates an order with a random `TXN…` ID, stores it in memory, clears the cart and opens Order Success.

No money moves, nothing is sent to a server, and payment can't fail. Card and UPI details are not saved or sent.

### Suggested flow for a real gateway

This is a proposal. None of it exists in the app or is confirmed on the backend.

1. The app sends the cart and address to the backend.
2. The backend calculates the total and creates a payment order with the gateway (for example Razorpay or Cashfree).
3. The app opens the gateway's own checkout with that payment order ID.
4. The app sends the result to the backend, which verifies the signature.
5. The backend confirms the order. A gateway webhook covers cases where the app closes midway.
6. The app shows success, failure or pending.

Use the gateway's checkout in place of the current card form, so the app never handles card numbers. A native gateway SDK also needs a development build, because it won't run in Expo Go.

## 6. Where data is stored

| Data | Location | Survives restart? |
|---|---|---|
| Guest session token | SecureStore | Yes |
| Delivery location, invoice folder | AsyncStorage | Yes |
| User, cart, orders, addresses, language | Memory | **No** |

## 7. Fix before release

1. **Login is open.** Any phone number works with `123456`, and Google login needs no account. Saving a profile as a guest also counts as being signed in.
2. **No real payments or orders.** See section 5.
3. **Cart and checkout totals differ.** A ₹100 cart shows ₹145 in the cart and ₹103 at checkout:

   | | Cart | Checkout |
   |---|---|---|
   | Delivery | ₹40, free above ₹500 | ₹5.99, free above ₹50 |
   | Tax | 5% | 8% |
   | Discount | None | ₹5 |

4. **Data is lost on restart.** This includes the cart and order history.
5. **"Use current location" on the manual address screen is fake.** It always saves the same New Delhi coordinates.
6. **The category banner on Home opens an unfiltered list.** It passes `category`, but the product list reads `categoryId`.
7. **`.env` is committed to git.** Add it to `.gitignore` before any secret goes in it. `EXPO_PUBLIC_` values are also visible inside the built app.

## 8. Run and build

```bash
npm install
npm start                                            # then press a (Android), i (iOS) or w (web)
npx eas-cli build --profile preview --platform android   # installable APK
```

| Folder | Contents |
|---|---|
| `src/screens` | One folder per feature |
| `src/components` | Shared UI |
| `src/context` | Auth, cart, orders and language state |
| `src/services` | API client, product service, storage |
| `src/data` | Mock data |
| `src/constants`, `src/core` | Translations, colours, theme and types |
