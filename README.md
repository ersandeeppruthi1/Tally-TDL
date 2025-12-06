# 📘 Tally Donor Management -- TDL Customization

A complete Tally Prime TDL module for managing donor information,
storing document links, verifying donors, and generating categorized
donor reports.\
This customization enhances Ledger screens with additional fields and
adds three powerful donor reports under a custom menu.

## 🚀 Features

### 🔹 1. Enhanced Ledger Screen

Adds new UDF fields for donor details:

-   Mobile Number\
-   Aadhar Name\
-   Aadhar Number\
-   Nickname\
-   File URL / Attachment Link\
-   Verified (Logical field)

Also includes a button:

    Open Attachment (Alt + V)

This opens the stored URL from the ledger.

### 🔹 2. Donor Categorization

Filters donors using a primary group:

    Donation Debtors

### 🔹 3. Custom Donor Reports

A new report menu is added in:

    Gateway of Tally → Sandeep Reports

Reports include:

-   All Donors\
-   Verified Donors\
-   Unverified Donors

### 🔹 4. Group Filter (F2)

A dynamic filter that lets you select any ledger group and refresh all
donor reports.

### 🔹 5. UDF Definitions Included

  UDF Name         Type      ID
  ---------------- --------- ------
  LedgerLink       String    1000
  LedgerVerified   Logical   1001
  MobileNumber     String    1002
  AadharName       String    1003
  AadharNumber     String    1004
  NickName         String    1005

## 🛠 Installation

1.  Save the `.tdl` file on your computer.
2.  Open **Tally → F1: Help → TDL & Add-On → F4: Manage Local TDL**.
3.  Set **Load TDL File** to **Yes**.
4.  Select the `.tdl` file path.
5.  Restart Tally.

## 📝 Usage Guide

### 1️⃣ Add/Edit Ledger

Go to:

    Accounts Info → Ledgers → Create/Alter

### 2️⃣ Open Attachment (URL)

Inside Ledger screen press:

    Alt + V

### 3️⃣ Access Donor Reports

Navigate to:

    Gateway of Tally → Sandeep Reports

### 4️⃣ Apply Group Filter

Inside any donor report press:

    F2

## 🤝 Contributing

You're welcome to contribute improvements like:

-   Additional donor UDFs\
-   Export to Excel / PDF\
-   Report formatting enhancements

## 📄 License

This TDL customization can be used and modified freely.
