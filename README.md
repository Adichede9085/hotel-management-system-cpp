# Hotel Management System (C++)

A console application for running a small hotel: rooms, check-in, check-out, billing and guest reports. An early project for practising object-oriented C++.

## Features

- Add, search and delete rooms
- Check guests in and out
- List available rooms and search guests by name
- Print a guest summary report
- A separate sign-up and login program that validates names, emails and passwords

| Adding a room | Guest summary report |
|---|---|
| ![Adding a room](screenshots/managing-rooms-adding-a-room.png) | ![Guest summary report](screenshots/guest-summary-report.png) |

## Run it

Needs Windows and MinGW, because the programs use `conio.h` and `cls`.

```bash
g++ HotelManagement.cpp -o hotel && hotel
g++ LoginRegistration.cpp -o login && login
```

Data is kept in memory only, so it is lost when the program closes. The next step would be saving it to a file or database.
