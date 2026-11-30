# Bank Management System (Python)

A command-line banking application built with Python classes and JSON file storage. Account data is saved in `data.json`, so it stays between runs.

## Features
- Create an account (age 18+ and 4-digit PIN validation, auto-generated account number)
- Deposit money (limit of 10,000 per transaction)
- Withdraw money (balance check)
- View account details
- Update name, email and PIN
- Delete an account

## Concepts Used
- Python classes, methods, `@staticmethod` and `@classmethod`
- File handling with the `json` module and `pathlib`
- List comprehensions to find accounts
- Input validation and exception handling
- `random` and `string` modules for account number generation

## Project Structure
```
bank-management-python/
├── main.py       # Bank class and menu
├── data.json     # Sample account data (dummy data only)
└── README.md
```

## How to Run
1. Install Python 3.8 or later.
2. Clone this repository and open the folder:
   ```
   git clone https://github.com/zoharashaik/bank-management-python.git
   cd bank-management-python
   ```
3. Run the program:
   ```
   python main.py
   ```
4. Enter a number from the menu:
   ```
   press 1 to create an account
   press 2 to deposit the money
   press 3 to withdraw the money
   press 4 to show the details
   press 5 to update the details
   press 6 to delete the account
   ```

## Sample Output
```
Enter your response: 1
Enter your name: Zohara
Enter your age: 22
Enter your email: zohara@example.com
Enter your pin: 1234
account has been created successfully
name : Zohara
age : 22
email : zohara@example.com
pin : 1234
accountno. : a7K#2m
balance : 0
note down your account number
```

## Sample Data
`data.json` contains dummy accounts for testing only. Do not store real details in it.

## Future Improvements
- Hash PINs instead of storing them as plain text
- Add transaction history
- Keep the menu running in a loop until the user chooses to exit
- Add a login session so the account number and PIN are not asked for each action
- Add unit tests
