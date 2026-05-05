# NEXT-WAVE
CertifyMe Full Stack Intern Assessment
import re
import json
import os

DB_FILE = "admins.json"


# Load existing admins
def load_admins():
    if not os.path.exists(DB_FILE):
        return []
    with open(DB_FILE, "r") as file:
        return json.load(file)


# Save admins to file
def save_admins(admins):
    with open(DB_FILE, "w") as file:
        json.dump(admins, file, indent=4)


# Validate email format
def is_valid_email(email):
    pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'
    return re.match(pattern, email)


# Check if email already exists
def email_exists(email, admins):
    return any(admin["email"] == email for admin in admins)


# Signup function for admin
def admin_signup():
    print("=== Admin Sign Up ===")

    full_name = input("Full Name: ").strip()
    email = input("Email: ").strip()
    password = input("Password: ").strip()
    confirm_password = input("Confirm Password: ").strip()

    # Validation of account
    if not full_name or not email or not password or not confirm_password:
        print("Error: All fields must be filled.")
        return

    if not is_valid_email(email):
        print("Error: Invalid email format.")
        return

    if len(password) < 8:
        print("Error: Password must be at least 8 characters.")
        return

    if password != confirm_password:
        print("Error: Passwords do not match.")
        return

    admins = load_admins()

    if email_exists(email, admins):
        print("Error: Account with this email already exists.")
        return

    # Save new admin
    new_admin = {
        "full_name": full_name,
        "email": email,
        "password": password  # Note: In real apps, hash passwords!
    }

    admins.append(new_admin)
    save_admins(admins)

    print("Signup successful! Redirecting to login page...")


# Run the signup flow
if __name__ == "__main__":
    admin_signup()
