# 🏥 CareConnect — AI Telemedicine Appointment Scheduler Chatbot

## 🎯 Problem Statement
In the modern healthcare sector, booking an appointment often involves long phone calls, navigating complex websites, and waiting in queues. Patients need a seamless, accessible, and fast way to find the right doctor, particularly when experiencing specific health issues requiring specialized care. 

## 💡 Our Approach & What We Have Done
We built **CareConnect**, an AI-powered conversational telemedicine chatbot designed to simplify healthcare access. Instead of filling out cumbersome forms, patients interact with an intuitive chat interface. The system intelligently gathers patient details, identifies the appropriate medical specialization based on the reported health issue, and guides the patient through selecting a hospital branch, doctor, date, and time slot. 

This project delivers a complete end-to-end solution, including:
- **New & Existing Patient Registration**: Seamlessly handles first-time users and returning patients using their Patient ID.
- **Location-Based Filtering**: Guides users to select their state, city, and local hospital branch.
- **Specialization Matching**: Translates plain-language health concerns (e.g., "skin problem") into medical specializations (e.g., "Dermatologist").
- **Smart Scheduling & Rescheduling**: Complete lifecycle management for booking, rescheduling, and canceling appointments with dynamic timeslot generation.
- **Patient Dashboard**: A dedicated portal to view and manage active appointments.

---

## 🛠️ Libraries & Tech Stack Used

This project relies on a lightweight, efficient, and modern tech stack. The primary Python libraries utilized include:

| Library | Purpose & Usage |
|---------|-----------------|
| `Flask (>=3.0.0)` | The core web framework used to serve the frontend templates, handle API requests, and manage secure user sessions for the chatbot state machine. |
| `requests (>=2.31.0)` | Used within `sarvam_client.py` to make external HTTP calls to the Sarvam AI API for intelligent natural language processing. |
| `python-dotenv (>=1.0.0)` | Securely loads environment variables (like secret keys and API keys) from a `.env` file into the application context. |
| `os`, `json`, `random`, `string`, `datetime` | Standard Python libraries extensively used for file handling, generating IDs, managing dates/times, and handling JSON data structures. |

*Note: The frontend is built using Vanilla HTML5, CSS3 (featuring a dark glassmorphism aesthetic), and modern JavaScript (ES6+), requiring no additional heavy frontend frameworks.*

---

## ⚙️ How the Code Works (Application Workflow)

The application operates primarily as a **Session-Based State Machine** running on the Flask backend (`app.py`). Here is the step-by-step workflow of the code:

1. **Initialization (`app.py`)**: 
   - Flask server starts, loads environment variables, and initializes the session key.
   - Helper functions are loaded to read/write JSON files (our mock database).
2. **User Interaction & State Management**:
   - Every time the user sends a message, `handle_message(user_text)` determines the active state of the user via `session.get("chat_state")`.
   - The application has **17 distinct states** (e.g., `WELCOME`, `NEW_PATIENT_NAME`, `STATE_SELECTION`, `DOCTOR_SELECTION`, `CONFIRM_BOOKING`).
3. **Context Gathering**:
   - As the user traverses the states, data is saved in a session `ctx` (context) dictionary (e.g., storing the selected date, doctor ID, and health issue).
4. **Logic & Matching**:
   - The state handlers apply logic at each step. For example, in `NEW_PATIENT_ISSUE`, the selected health issue is mapped to a specific medical `specialization`. Later, in `BRANCH_SELECTION`, the system filters available branch doctors to only show those matching the required specialization.
5. **Finalization (`CONFIRM_BOOKING`)**:
   - Upon confirmation, a unique Appointment ID (`APT-YYYY-MM-DD-XXXX`) is generated via `generate_appointment_id()`. 
   - The `appointments.json` file is updated, and the chosen timeslot is marked as booked in `doctors.json`.

---

## 📂 The Data: Structure, Creation, and Usage

Since this project aims to be highly portable and easy to run without setting up a complex SQL/NoSQL database, we opted for a local, file-based JSON architectural approach. All data resides in the `data/` directory.

### How We Created This Data
We carefully crafted synthetic dataset files that mimic a real-world multi-branch hospital network. The data encompasses realistically distributed hospital branches across major Indian cities, along with diverse doctor profiles, realistic consultation fees, and varied schedules.

### What Data We Provided & Its Uses

1. **`states.json`** 
   - **Usage**: Stores the hierarchy of available states and cities.
   - **Purpose**: Used during the location selection phase to dynamically display cities based on the chosen state.

2. **`hospitals.json`**
   - **Usage**: Contains branch details including ID, name, address, city, state, and a list of `doctor_ids` affiliated with that branch.
   - **Purpose**: Used to filter hospitals when a user picks a city and links the hospital to the specific doctors practicing there.

3. **`doctors.json`**
   - **Usage**: Profiles for 16 specialized doctors. Stores ID, name, specialization, rating, experience, fee, working days, total available slots, and a nested dictionary of `booked_slots`.
   - **Purpose**: Powers the "Doctor Selection" phase. It dynamically updates whenever a slot is booked or released to prevent double-booking.

4. **`patients.json`**
   - **Usage**: A registry of registered patients (mocked with initial data, updated live). Stores Patient ID (e.g., `P001`), Name, Age, DOB, and appointment history.
   - **Purpose**: Allows "Existing Patients" to quickly log in with their Patient ID and immediately pull up their last visited doctor and branch.

5. **`appointments.json`**
   - **Usage**: The centralized ledger of all bookings. Stores full details including Patient ID, Doctor ID, Branch ID, Date, Time, and Status (Confirmed/Rescheduled/Cancelled).
   - **Purpose**: Acts as the primary source of truth for the Patient Dashboard. It is queried during reschedule/cancel operations using the Appointment ID token.

---

## 🚀 Quick Start

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd "Telemedicine Appointment Scheduler Chatbot"
   ```
2. **Install dependencies:**
   ```bash
   pip3 install -r requirements.txt
   ```
3. **Run the server:**
   ```bash
   python3 app.py
   ```
4. **Access the application:**
   Open your browser and navigate to `http://127.0.0.1:5000`
