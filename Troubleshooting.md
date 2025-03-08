# Troubleshooting

This section provides solutions to common issues and errors you may encounter while using the **Pharmacy Management System**. If you face any problems, follow the steps below to resolve them.

---

## Table of Contents
1. [Database Connection Errors](#database-connection-errors)
2. [Printer Setup for Bill Printing](#printer-setup-for-bill-printing)
3. [Application Crashes](#application-crashes)
4. [Report Export Issues](#report-export-issues)
5. [General Tips](#general-tips)

---

## Database Connection Errors

### Symptoms
- The application fails to start.
- Error messages like `Error connecting to MySQL Database` appear.

### Solutions
1. **Check MySQL Server**:
   - Ensure the MySQL server is running.
   - Verify that the MySQL service is active on your system.

2. **Verify Connection Details**:
   - Open the `inde99.py` file.
   - Check the `create_connection()` function for correct database details:
     ```python
     connection = mysql.connector.connect(
         host='localhost',
         database='pharmacy',
         user='root',
         password='yourpassword'
     )
     ```
   - Replace `yourpassword` with your actual MySQL password.

3. **Test Database Connection**:
   - Use a MySQL client (e.g., MySQL Workbench) to test the connection with the same credentials.

4. **Re-import the Database Schema**:
   - Drop the existing `pharmacy` database.
   - Re-import the SQL schema file provided in the project.

---

## Printer Setup for Bill Printing

### Symptoms
- Bills are not printing.
- Error messages like `Printer not found` appear.

### Solutions
1. **Check Printer Connection**:
   - Ensure the printer is properly connected to your system.
   - Verify that the printer is set as the default printer.

2. **Install Required Drivers**:
   - Install the latest drivers for your printer.
   - Restart your computer after installing the drivers.

3. **Test Printer**:
   - Print a test page from your system's printer settings.
   - Ensure the printer is functioning correctly.

4. **Check Application Permissions**:
   - Ensure the application has permission to access the printer.
   - Run the application as an administrator if necessary.

---

## Application Crashes

### Symptoms
- The application closes unexpectedly.
- Error messages appear in the console.

### Solutions
1. **Check Console Logs**:
   - Run the application from the terminal or command prompt.
   - Look for error messages in the console output.

2. **Verify Dependencies**:
   - Ensure all required libraries are installed:
     ```bash
     pip install customtkinter mysql-connector-python tkcalendar pandas
     ```

3. **Restart the Application**:
   - Close the application completely and restart it.

4. **Check for Updates**:
   - Ensure you are using the latest version of the application.
   - Pull the latest changes from the GitHub repository:
     ```bash
     git pull origin main
     ```

---

## Report Export Issues

### Symptoms
- Reports are not exporting to Excel.
- Error messages like `Export failed` appear.

### Solutions
1. **Install Required Libraries**:
   - Ensure `pandas` and `openpyxl` are installed:
     ```bash
     pip install pandas openpyxl
     ```

2. **Check File Permissions**:
   - Ensure you have write permissions in the directory where the report is being saved.

3. **Verify Excel Installation**:
   - Ensure Microsoft Excel or a compatible program is installed on your system.

4. **Retry Export**:
   - Close other applications that might be using Excel.
   - Retry exporting the report.

---

## General Tips

### 1. **Keep the System Updated**
   - Regularly update the application and its dependencies to avoid compatibility issues.

### 2. **Backup Your Database**
   - Regularly back up the `pharmacy` database to prevent data loss.

### 3. **Check Logs for Errors**
   - Always check the console or log files for detailed error messages.

### 4. **Restart the Application**
   - If you encounter any issues, try restarting the application.

### 5. **Contact Support**
   - If the issue persists, contact the development team or raise an issue on the [GitHub repository](#).

---

## FAQs

### 1. **What should I do if the application freezes?**
   - Close the application and restart it. If the issue persists, check the console for error messages.

### 2. **Why can't I see any data in the reports?**
   - Ensure the database is populated with data. If the issue persists, check the database connection.

### 3. **How do I reset the application settings?**
   - Delete the configuration file (if any) and restart the application.

---

**Back to [Home](#)**

---