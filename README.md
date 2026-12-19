# Park Assist

**Park Assist** is a smart parking finder and reservation platform inspired by leading mobility and parking apps including **SpotHero, ParkWhiz, ParkMobile, JustPark, Parkopedia, Way.com, PayByPhone, BestParking, Neighbor, and SpotAngels**.

Designed as a fast, responsive, zero-dependency single-page web application, Park Assist connects drivers with real-time parking availability across commercial garages, airport lots, and peer-to-peer (P2P) private driveways.

---

## Key Features

- **Live Discovery & Map Engine**: Interactive split-screen interface with a clickable map, dynamic price pins, location search, and instant filtering by Hourly, Daily, or Monthly rates as well as amenities (EV Charging, Covered, 24/7 Access, P2P Driveway, Valet).
- **Smart Booking & QR Digital Passes**: Seamless reservation flow with duration selection, license plate entry, transparent price breakdown, and instant Digital QR Pass generation for contactless entry.
- **Hybrid Supply (Commercial Garages + P2P Driveways)**: Unified marketplace combining high-capacity commercial garages and airport lots with affordable residential and private driveways.
- **Find My Parked Car Pin**: One-click parked car pin saver and locator so you never lose track of where you parked.
- **Host Dashboard ("List Your Space")**: Built-in P2P host modal allowing property owners to list their driveway or parking space and immediately publish it to the live marketplace.

---

## Getting Started

### Run Locally
Because Park Assist is a self-contained single-page application (`index.html`), no build step or package manager is required:

1. Clone or download this repository (`intellix-era/park-assist`).
2. Open `index.html` directly in any modern web browser (Chrome, Firefox, Safari, Edge).

### Deploy via GitHub Pages
1. Go to **Settings -> Pages** in your GitHub repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the `main` branch and `/ (root)` folder, then click **Save**.
4. Your site will be live at your GitHub Pages URL (`<username>.github.io/park-assist`).

### Deploy via Cloudflare Pages
1. Log in to the **Cloudflare Dashboard** and navigate to **Workers & Pages -> Create application -> Pages**.
2. Connect your GitHub account and select the `park-assist` repository.
3. Leave the **Build command** blank and set the **Build output directory** to `/`.
4. Click **Save and Deploy** to publish globally on Cloudflare's edge network.
