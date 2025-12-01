# React Native & Expo Learning Plan (Search-Informed)

This learning plan is designed for an experienced developer. It has been generated based on recent tutorials and documentation to provide a current and effective path into mobile development with React Native, Expo, and Supabase.

---

### **Phase 1: Fundamentals & Modern Project Setup (1 Week)**

The ecosystem has evolved. The latest best practice is to start with `create-expo-app` which sets up a modern, TypeScript-first project with file-based routing included.

- [ ] **Prerequisites:**
  - [ ] Install **Node.js (LTS version)**.
  - [ ] On your physical phone, install the **Expo Go** app from the App Store / Play Store. This is essential for rapid testing.
- [ ] **Create Your Project:**
  - [ ] In your terminal, run `npx create-expo-app@latest my-app`. This command scaffolds a new project with **Expo Router** pre-configured.
  - [ ] `cd my-app` and run `npx expo start` to launch the development server.
  - [ ] Scan the QR code with your phone's Expo Go app to see your live application.
- [ ] **Learn Core Components:** Get hands-on with the essential UI building blocks.
  - [ ] `View`, `Text`, and `StyleSheet` for basic structure and styling with Flexbox.
  - [ ] `Image` for displaying assets.
  - [ ] `ScrollView` and `FlatList` for handling scrollable content and lists.
  - [ ] `TextInput` for user input.
  - [ ] `Pressable` (the modern standard) and `Button` for handling user touch interactions.
- [ ] **Explore the Project Structure:**
  - [ ] Understand the `app/` directory, where every file becomes a route thanks to Expo Router.
  - [ ] Look at `app/_layout.tsx`, which defines the root navigation structure.
  - [ ] Differentiate between the `assets/` directory (for static files like images/fonts) and the `components/` directory (for your reusable React components).

---

### **Phase 2: Navigation with Expo Router (1 Week)**

Forget complex navigation setup. Modern Expo development uses file-based routing, which is more intuitive and powerful.

- [ ] **Understand File-Based Routing:**
  - [ ] Create a new file, `app/about.tsx`, and see it automatically become a navigable screen at the `/about` route.
- [ ] **Master Navigational Components:**
  - [ ] Use the `<Link />` component to declaratively navigate between routes (e.g., `<Link href="/about">Go to About</Link>`).
  - [ ] Use the `useRouter` hook for imperative navigation (e.g., `router.push('/about')` or `router.back()`).
- [ ] **Implement Different Navigation Patterns:**
  - [ ] **Stack Navigation:** Configure the default stack navigator in `app/_layout.tsx` to customize screen titles and options using `<Stack.Screen>`.
  - [ ] **Tab Navigation:** Create a directory like `app/(tabs)` with its own `_layout.tsx` file. Inside this layout, use the `<Tabs>` component to define your tab bar, with each screen corresponding to a file in the `(tabs)` directory.
  - [ ] **Dynamic Routes:** Create a screen for viewing item details by naming the file with brackets, like `app/posts/[id].tsx`. Learn to use the `useLocalSearchParams` hook to retrieve the `id` parameter from the URL.

---

### **Phase 3: Backend with Supabase (2 Weeks)**

Leverage your PostgreSQL skills by using Supabase for authentication, database, and storage, all protected by Row Level Security (RLS).

- [ ] **Set Up Supabase:**
  - [ ] Create a new project on the Supabase Dashboard.
  - [ ] In the SQL Editor, find and run a starter script like "User Management Starter" to create `profiles` tables and enable RLS policies.
  - [ ] In your project settings, find your **Project URL** and **anon key**.
- [ ] **Integrate Supabase into Expo:**
  - [ ] Install the necessary packages: `npm install @supabase/supabase-js @react-native-async-storage/async-storage`.
  - [ ] Create a client utility file (`lib/supabase.ts`) to initialize the Supabase client, making sure to pass `AsyncStorage` to the `auth.storage` option so user sessions persist.
- [ ] **Implement Authentication:**
  - [ ] Build a component for Sign Up (`supabase.auth.signUp`) and Sign In (`supabase.auth.signInWithPassword`). Remember that email confirmation is on by default.
  - [ ] In your app's root, use `supabase.auth.onAuthStateChange` to listen for login/logout events and display either the auth flow or the main app.
- [ ] **Perform Database Operations:**
  - [ ] Interact with your PostgreSQL database directly from the client.
  - [ ] **Read:** `supabase.from('profiles').select('*').eq('id', user.id).single()`.
  - [ ] **Update:** `supabase.from('profiles').upsert({ id: user.id, ...updates })`.
  - [ ] Practice creating and deleting records, and get comfortable with the Supabase query syntax.

---

### **Phase 4: Building & Deploying with EAS (1 Week)**

Expo Application Services (EAS) is the cloud-based toolchain for building and submitting your app to the stores.

- [ ] **Install and Configure EAS:**
  - [ ] Install the CLI: `npm install -g eas-cli`.
  - [ ] Log in with your Expo account: `eas login`.
  - [ ] Configure your project: `eas build:configure`. This will create an `eas.json` file where you manage build profiles.
- [ ] **Create a Production Build:**
  - [ ] Start the build process in the cloud: `eas build --platform all --profile production`.
  - [ ] EAS will guide you through creating and managing the necessary app signing credentials (for Android) and provisioning profiles (for iOS).
  - [ ] Monitor the build link provided by the CLI. Once finished, download the `.aab` (Android) and `.ipa` (iOS) files.
- [ ] **Submit to the App Stores:**
  - [ ] First, create an app listing in Google Play Console and Apple App Store Connect.
  - [ ] Run the submission command: `eas submit --platform all`.
  - [ ] The CLI will prompt you to select the build you just made and will upload it to the appropriate store.
  - [ ] **Note:** For the final release, you still need to log in to the respective store consoles to complete the submission process (e.g., move from TestFlight to review on iOS).

---

### **Phase 5: Push Notifications (1 Week)**

Engage users by sending them timely and relevant notifications.

- [ ] **Install Notification Libraries:**
  - [ ] Run `npx expo install expo-notifications expo-device expo-constants`.
- [ ] **Request Permissions:**
  - [ ] Write a function that checks for `Device.isDevice` and then requests notification permissions from the user. Handle cases where permission is denied.
- [ ] **Get the Expo Push Token:**
  - [ ] After getting permission, call `Notifications.getExpoPushTokenAsync()` to get the unique token for the device.
  - [ ] Save this token to your backend (e.g., in a `users` table in Supabase) so you can send notifications to this specific user later.
- [ ] **Handle Incoming Notifications:**
  - [ ] Set up a notification handler using `Notifications.setNotificationHandler()` to decide how the app should behave when a notification is received while it's in the foreground (e.g., show an alert).
  - [ ] Add event listeners for `addNotificationReceivedListener` (when a notification is received) and `addNotificationResponseReceivedListener` (when a user taps on a notification) to handle interactions.
- [ ] **Send a Test Notification:**
  - [ ] Use the [Expo Push Notification Tool](https://expo.dev/notifications) to send a test message to your device using the token you logged.
  - [ ] Create a server-side function (e.g., a Supabase Edge Function) that sends a POST request to Expo's push API (`https://exp.host/--/api/v2/push/send`) to trigger notifications programmatically.

---

### **Phase 6: Accepting Payments with Stripe (1 Week)**

Monetize your application by integrating a secure and robust payment system.

- [ ] **Install Stripe SDK:**
  - [ ] Run `npx expo install @stripe/stripe-react-native`.
- [ ] **Configure Stripe:**
  - [ ] Wrap your app's root component in the `<StripeProvider>` and provide your publishable key.
  - [ ] For Apple Pay, add your `merchantIdentifier` to your `app.json`.
- [ ] **Backend Setup for Payments:**
  - [ ] On your backend (e.g., using Supabase Edge Functions), create an endpoint that creates a `PaymentIntent` using the Stripe Node.js library. This endpoint should return the `client_secret` of the PaymentIntent to your app.
- [ ] **Implement the Payment Flow:**
  - [ ] Use the `useStripe` hook to get access to the Stripe object in your component.
  - [ ] Implement the **Payment Sheet**. This is Stripe's recommended, pre-built UI for a streamlined checkout experience.
  - [ ] Call `initPaymentSheet` with the `client_secret` from your backend.
  - [ ] Call `presentPaymentSheet` to show the UI to the user.
  - [ ] Handle the payment result (success, failure, or canceled).
- [ ] **(Optional) Explore other UI options:**
  - [ ] Look into the `CardField` component for a more custom, embedded credit card form.

Good luck, and have fun building!
