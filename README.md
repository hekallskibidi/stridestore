# StrideStore

A sneaker shop app in Flutter, from browsing to order history. My project from a Sanbercode Flutter course, built session by session in November and December 2026.

The app is in [`e_commerce/`](e_commerce).

## What it does

- Shows a catalogue with search, categories and sorting
- Keeps the wishlist and the cart on the phone
- Signs you in with email and password, and asks for that before checkout
- Lets you pick which cart items to order, with courier, tax and coupon in the total
- Saves the order in Firestore and shows your orders as they change
- Has a light and a dark theme

It is a course project. No money moves, and no shoes are sent.

## Worth a look

- **The shop opens without internet.** The app asks the server first and uses the copy on the phone if that fails. See [`product_repository.dart`](e_commerce/lib/app/data/repository/product_repository.dart).
- **A failed order keeps your cart.** Items leave the cart only after the order is saved, and only the ones you ordered. See [`checkout_controller.dart`](e_commerce/lib/app/modules/checkout/controllers/checkout_controller.dart).
- **You return to where you were.** Someone sent to sign in at checkout goes back to checkout afterwards. See [`auth_middleware.dart`](e_commerce/lib/app/core/middleware/auth_middleware.dart).
- **The database rules let buyers read only their own orders.** Buyers cannot change or delete an order. See [`firestore.rules`](e_commerce/firestore.rules).

## Built with

Flutter, Dart, GetX (MVVM), Dio, Hive CE, Firebase Authentication and Cloud Firestore. Products come from [DummyJSON](https://dummyjson.com).

## Run it

```bash
cd e_commerce
flutter pub get
flutter run
```

## What came with the course

The course gave us the brief and the starter: the screens and both themes, without any logic behind them. The working app was added on top of that. Each session has its own branch, from `tugas-sesi-02` to `tugas-sesi-12`.

## Known limits

- Every order is saved as finished (`Selesai`), as the course asked. No one processes it.
- Automatic tests cover only how an order is saved and read back.

My other Flutter app is [Nonton Yuk](https://github.com/hekallskibidi/nontonyuk).
