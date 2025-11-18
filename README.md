## Develop a Single Page Application (SPA) using React Router

## Reg No: 212223040130 

## Program:

main.jsx
```
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import { BrowserRouter } from "react-router-dom";
import { AuthProvider } from "./auth/AuthContext";

ReactDOM.createRoot(document.getElementById("root")).render(
  <BrowserRouter>
    <AuthProvider>
      <App />
    </AuthProvider>
  </BrowserRouter>
);
```

App.jsx
```
import { Routes, Route } from "react-router-dom";
import Home from "./pages/Home";
import Login from "./pages/Login";

import Dashboard from "./pages/dashboard/Dashboard";
import Profile from "./pages/dashboard/Profile";
import Settings from "./pages/dashboard/Settings";
import Notifications from "./pages/dashboard/Notifications";

import ProtectedRoute from "./components/ProtectedRoute";

function App() {
  return (
    <Routes>

      {/* Public */}
      <Route path="/" element={<Home />} />
      <Route path="/login" element={<Login />} />

      {/* Protected Dashboard */}
      <Route
        path="/dashboard"
        element={
          <ProtectedRoute>
            <Dashboard />
          </ProtectedRoute>
        }
      >
        <Route path="profile" element={<Profile />} />
        <Route path="settings" element={<Settings />} />
        <Route path="notifications" element={<Notifications />} />
      </Route>

    </Routes>
  );
}

export default App;
```
AuthContext.jsx
```
import { createContext, useContext, useState } from "react";
import { useNavigate } from "react-router-dom";

const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const navigate = useNavigate();
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  const login = () => {
    setIsLoggedIn(true);
    navigate("/dashboard/profile");
  };

  const logout = () => {
    setIsLoggedIn(false);
    navigate("/login");
  };

  return (
    <AuthContext.Provider value={{ isLoggedIn, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
};

export const useAuth = () => useContext(AuthContext);
```
ProtectedRoute.jsx
```
import { Navigate } from "react-router-dom";
import { useAuth } from "../auth/AuthContext";

const ProtectedRoute = ({ children }) => {
  const { isLoggedIn } = useAuth();

  if (!isLoggedIn) {
    return <Navigate to="/login" replace />;
  }
  return children;
};

export default ProtectedRoute;
```
Home.jsx
```
import { Link } from "react-router-dom";

const Home = () => {
  return (
    <div>
      <h1>Home Page</h1>
      <Link to="/login">Go to Login</Link>
    </div>
  );
};

export default Home;
```
Login.jsx
```
import { useAuth } from "../auth/AuthContext";

const Login = () => {
  const { login } = useAuth();

  return (
    <div>
      <h1>Login Page</h1>
      <button onClick={login}>Login</button>
    </div>
  );
};

export default Login;
```
Dashboard.jsx
```
import { Link, Outlet } from "react-router-dom";
import { useAuth } from "../../auth/AuthContext";

const Dashboard = () => {
  const { logout } = useAuth();

  return (
    <div>
      <h1>Dashboard</h1>

      <nav>
        <Link to="profile">Profile</Link> |{" "}
        <Link to="settings">Settings</Link> |{" "}
        <Link to="notifications">Notifications</Link> |{" "}
        <button onClick={logout}>Logout</button>
      </nav>

      <hr />

      <Outlet />
    </div>
  );
};

export default Dashboard;
```
Profile.jsx
```
const Profile = () => {
  return <h2>Profile Page</h2>;
};

export default Profile;
```
Settings.jsx
```
const Settings = () => {
  return <h2>Settings Page</h2>;
};

export default Settings;
```
Notifications.jsx
```
const Notifications = () => {
  return <h2>Notifications Page</h2>;
};

export default Notifications;
```

## Output:

<img width="404" height="609" alt="image" src="https://github.com/user-attachments/assets/15f15f4a-4b70-429a-93e1-c1244482ccee" />



## Result:
The web page is succesfully created.
