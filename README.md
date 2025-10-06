# Next.js + Redux Toolkit Practice Project

This project demonstrates the integration of **Redux Toolkit** with **Next.js** for efficient state management, API handling, and data persistence. It covers the complete workflow from creating slices to managing global state and interacting with UI components.

---

Key Features

File and Folder Structure
Organized setup using separate `store` and `provider` directories for better scalability.

Sending and displaying data through UI components using Redux state.

Redux Slices
Creating and managing multiple slices for modular state control.

Data Storage
Implementing data storage and updates in Redux Toolkit.
Fetching Data
Retrieving and rendering data from the Redux store in the Next.js interface.

Deleting Data
Removing data from the Redux store with immediate UI updates.

Data Sharing Between Pages
Passing and managing data across multiple Next.js pages using the Redux global store.

Multiple Slice Management
Setting up and maintaining multiple slices under one Redux store.

Redux Hooks
Practical usage of `useDispatch` and `useSelector` hooks for accessing and modifying the Redux store.

API Integration
Handling asynchronous API calls using `createAsyncThunk` and middleware.

Local Storage Integration**
Implementing local storage to persist Redux state between page reloads.

## Technologies Used

- Next.js 13+
- React 18
- Redux Toolkit
- Redux DevTools
- Axios (for API requests)
- Local Storage API

---

## Setup Instructions

```bash
# Clone this repository
git clone https://github.com/AbdulMateen645/Redux-Toolkit.git

# Navigate into the project directory
cd <your-repo>

# Install dependencies
npm install

# Start the development server
npm run dev

# Open http://localhost:3000 in your browser
