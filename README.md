# WebService Contacts

COMP3074 - Mobile Application Development I, Lab Exercise 9
Yash Zinzuvadiya - 101475983

Jetpack Compose app that loads users from
[JSONPlaceholder](https://jsonplaceholder.typicode.com/users) with Retrofit.

- Contact list with loading, success and error states
- Details screen that requests `/users/{id}` and shows the full record
- Tapping the phone number opens the dialer (`ACTION_DIAL`)

## Structure

- `model/` - data classes
- `network/` - Retrofit interface and instance
- `ui/` - list and details screens

## Run

Open the folder in Android Studio and run it on an emulator or device with
internet access (min SDK 24).

## Screenshots

| Contact list | Details | Dialer | No network |
| --- | --- | --- | --- |
| ![](screenshots/1-contact-list.png) | ![](screenshots/2-contact-details.png) | ![](screenshots/3-dialer.png) | ![](screenshots/4-network-error.png) |
