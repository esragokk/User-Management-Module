# User-Management-Module
Technical UI requirements and behavior specifications for the User Management Interface.
# User Management Module - UI Specification Document

## 1. Overview
This document outlines the user interface requirements and behaviors for the **User Management Screen**. The goal is to provide administrators with a unified view to list, filter, add, and edit system users.

**Target Audience:** Frontend Developers, QA Engineers.  
**Format:** Master-Detail View (Left panel: List, Right panel: Form).

---

## 2. Page Layout & Global Actions

The page is divided into two main sections: the **User List (Left Panel)** and the **User Details Form (Right Panel)**. A global toolbar sits at the top.

### 2.1 Top Toolbar
| Component | Type | Default State | Behavior / Action |
| :--- | :--- | :--- | :--- |
| **+ New User** | Button (Blue) | Enabled | Clears the Right Panel form fields to allow entry of a new user. Changes Right Panel header to "New User". |
| **Hide Disabled User** | Checkbox | **Checked** | When checked, the Left Panel Grid must hide rows where `Enabled = false`. When unchecked, all users are shown. |
| **Save User** | Button (Blue) | Enabled | Submits the form data in the Right Panel. Triggers validation before API call. |

---

## 3. Left Panel: User List Grid

A data grid displaying the summary of users.

### 3.1 Columns
The grid must support the following columns with sorting and filtering capabilities:

1.  **ID**: Integer. (Sortable, Filterable)
2.  **User Name**: String. (Sortable, Filterable)
3.  **Email**: String. (Sortable, Filterable)
4.  **Enabled**: Boolean (True/False). (Sortable, Filterable)

### 3.2 Component Requirements
* **Sorting:** Clicking on a column header should toggle sorting (Ascending/Descending).
* **Filtering:** Each column header must have a filter icon (funnel) allowing the user to search/filter specific values.
* **Selection:**
    * Rows must be selectable.
    * Active row should be highlighted (e.g., Light Blue background as seen in the mockup).
    * **Interaction:** Clicking a row populates the **Right Panel** with that user's details for editing.

---

## 4. Right Panel: User Form

This section handles both creating new users and editing existing ones.

### 4.1 Header
* **Label:** Dynamic Text.
    * If creating a new user: Display **"New User"**.
    * If editing a user: Display **"Edit User: [Username]"** (or similar identifier).

### 4.2 Form Fields

| Field Label | Component Type | Validation / Constraints | Details |
| :--- | :--- | :--- | :--- |
| **Username** | Text Input | Required, Unique | The system login name. |
| **Display Name** | Text Input | Optional | Full name of the user. |
| **Phone** | Text Input | Numeric/Regex | Format validation may be required. |
| **Email** | Text Input | Required, Valid Email Format | e.g., `user@domain.com` |
| **User Roles** | Dropdown / Select | Multi-select allowed | Placeholder: "Select user roles...". <br> **Options:** `Guest`, `Admin`, `SuperAdmin`. |
| **Enabled** | Checkbox | Default: Unchecked (for new) | Determines if the user can log in. |

---

## 5. Page Behavior & States

### 5.1 Initial Load (Start State)
1.  The User List (Left Panel) loads data from the API.
2.  **"Hide Disabled User"** is checked by default; the list should exclude disabled users initially.
3.  The Right Panel is empty or set to "New User" state by default (unless business logic dictates selecting the first user automatically).

### 5.2 Creating a User
1.  User clicks **+ New User**.
2.  Left Panel selection is cleared (visual feedback).
3.  Right Panel form is reset/cleared.
4.  User fills fields and clicks **Save User**.
5.  **On Success:** A notification (Toast) appears, the new user is added to the Left Panel list, and the list refreshes.

### 5.3 Editing a User
1.  User clicks a row in the Left Panel (e.g., ID 2: Test User).
2.  Right Panel populates with `Test User`'s data.
3.  Header changes to "Edit User".
4.  User modifies data and clicks **Save User**.
5.  **On Success:** List updates with new values.

### 5.4 Responsiveness
* On smaller screens, the layout may need to stack (List on top, Form below) or use a modal for the form, though the desktop specification is Side-by-Side.

---

## 6. Technical Notes for Developers
* **Icons:** Use standard icon library (e.g., FontAwesome or Material Design) for Filter (Funnel) and Sort (Arrows) icons.
* **Color Palette:**
    * Primary Action Buttons: Blue (`#2E86C1` approx).
    * Header/Table Header: Dark Blue (`#005A9C` approx).
    * Selected Row: Light Blue (`#D6EAF8` approx).
* **Mockup Reference:** Please refer to the attached UI screenshot `user_management_mockup.png` for spacing and alignment.
