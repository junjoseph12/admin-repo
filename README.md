# Pack-N-Ship: Admin Web Portal

## 📌 Brief Description
**Pack-N-Ship Admin Portal** is the web-based administrative dashboard for a peer-to-peer shared-capacity logistics platform. While senders and providers use a mobile application, administrators use this portal to centralize platform oversight, ensure user legitimacy, and manage financial operations. 

It features a robust trust and security framework, including multi-tiered provider verification, escrow payment monitoring, dispute mediation, and an immutable blockchain ledger to audit delivery proofs and financial transactions.

### **Key Features:**
*   **Dashboard & Analytics:** Real-time overview of platform activity, total users, revenue, and pending verifications.
*   **Provider & Vehicle Verification:** Review and approve driver's licenses, selfie liveness checks, and OR/CR vehicle documents.
*   **User Management:** Oversee sender and provider accounts, monitor user activity, and issue strikes for policy violations.
*   **Delivery & Logistics Monitoring:** Track active deliveries, monitor route matching, and oversee shipment progress.
*   **Escrow & Payments:** Manage financial transactions, monitor escrow states, and handle payouts.
*   **Dispute Resolution:** Mediate conflicts between senders and providers.
*   **Blockchain Ledger Auditing:** View immutable records of delivery pickups, drop-offs, and financial transactions anchored on the Polygon network.

---

## 🛠️ Tech Stack
*   **Backend Framework:** Django (Python)
*   **Database:** Supabase (PostgreSQL)
*   **Blockchain Integration:** Web3.py / Polygon Amoy Testnet
*   **Frontend:** HTML, CSS (Custom Design System), JavaScript
*   **Storage:** Supabase Storage (for vehicle documents)

---

## 🚀 How to Set Up the Project

Follow these steps to run the admin portal locally.

### **1. Prerequisites**
*   [Python](https://www.python.org/downloads/) (Version 3.10+ recommended)
*   [Git](https://git-scm.com/)
*   A Supabase account and a Web3 Provider (e.g., Alchemy) account.

### **2. Clone the Repository**
```bash
git clone <your-repo-link-here>
cd admin/packnship
```

### **3. Create a Virtual Environment & Install Dependencies**
*   **Windows:**
    ```bash
    python -m venv venv
    venv\Scripts\activate
    ```
*   **macOS/Linux:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

Install the required packages:
```bash
pip install -r requirements.txt
```

### **4. Set Up Environment Variables**
Create a file named `.env` in the same directory as `manage.py` and add the following configuration. **(Replace the placeholder values with your actual credentials. Do NOT commit this file to GitHub).**

```env
# Database (Supabase)
DB_NAME=postgres
DB_USER=your_supabase_user
DB_PASSWORD=your_supabase_password
DB_HOST=your_supabase_host
DB_PORT=5432

# Django Secret Key
SECRET_KEY=your_django_secret_key

# Supabase Storage
SUPABASE_URL=your_supabase_project_url
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
SUPABASE_VEHICLE_DOCS_BUCKET=vehicle-documents

# Blockchain (Polygon Amoy)
BLOCKCHAIN_RPC_URL=your_alchemy_rpc_url
BLOCKCHAIN_PRIVATE_KEY=your_wallet_private_key
BLOCKCHAIN_NETWORK_NAME=Polygon Amoy Testnet
BLOCKCHAIN_EXPLORER_URL=https://amoy.polygonscan.com/tx/
```

### **5. Apply Database Migrations**
Ensure your Supabase database is running, then apply the Django migrations:
```bash
python manage.py migrate
```

### **6. Create a Superuser (Admin Account)**
Create an admin account to access the dashboard:
```bash
python manage.py createsuperuser
```

### **7. Run the Development Server**
Start the local server:
```bash
python manage.py runserver
```
Open your browser and navigate to `http://127.0.0.1:8000/` to access the login page.

---

## 📂 Project Structure Overview
*   `packnship/` - Main Django project configuration (settings, root URLs).
*   `web/` - The core Django app containing:
    *   `views/` - Business logic separated by module (dashboard, disputes, blockchain, etc.).
    *   `templates/` - HTML files for the UI, including partials and pages.
    *   `static/` - CSS, JS, and images for the admin design system.
    *   `blockchain.py` - Web3 integration for reading/writing to the Polygon network.
    *   `supabase_storage.py` - Configuration for handling vehicle document uploads.
*   `db.sqlite3` - Local database (though production uses Supabase PostgreSQL).

***
