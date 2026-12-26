# Android Shop

A shopping app for Android, written in Kotlin with Firebase as the backend. Built as a mobile development assignment.

<p>
  <img src="https://github.com/Renandorset/68902project/assets/144677047/4d0e4051-ce57-4ff0-9e98-a058fc820de2" alt="Screenshot of the Android Shop app" width="260">
  <img src="https://github.com/Renandorset/68902project/assets/144677047/9733fcc8-6c43-4b33-a225-492f384d984c" alt="Second screenshot of the Android Shop app" width="260">
</p>

## What it does

- Sign up and log in with email and password.
- Browse trending products, categories and brands on the home screen.
- Open a product, choose the quantity and add it to the cart.
- Remove items from the cart and place an order.
- See past orders.
- Edit the profile, including the profile picture.

## Tech stack

- Kotlin, Android Views with View Binding, Navigation component
- Firebase Authentication for accounts
- Cloud Firestore for products, carts and orders
- Firebase Realtime Database and Storage for user profiles and pictures
- Glide for loading images

## Where to look

The code is in `renanbarbosa_68902/app/src/main/java/com/example/renanbarbosa_68902`.

| Folder | Contents |
| --- | --- |
| `activities` | Login, sign-up, product details, product list and order confirmation |
| `ui` | Home, categories, cart, orders, profile and info screens |
| `adapters` | Lists of products, categories, cart items and orders |
| `models` | Data classes |

## Run it locally

1. Open the `renanbarbosa_68902` folder in Android Studio.
2. Create a Firebase project of your own and replace `app/google-services.json` with its file.
3. Run the app on an emulator or a phone. Products appear once you add them to Firestore.
