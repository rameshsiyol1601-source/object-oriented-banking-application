# object-oriented-banking-application

class BankAccount:
    def __init__(self, account_holder, account_number, balance=0):
        self.account_holder = account_holder
        self.account_number = account_number
        self.__balance = balance
        self.transactions = []

    def deposit(self, amount):
        if amount <= 0:
            print("Amount must be greater than zero.")
        else:
            self.__balance += amount
            self.transactions.append(f"Deposited: ₹{amount}")
            print(f"₹{amount} deposited successfully.")

    def withdraw(self, amount):
        if amount <= 0:
            print("Amount must be greater than zero.")
        elif amount > self.__balance:
            print("Insufficient balance.")
        else:
            self.__balance -= amount
            self.transactions.append(f"Withdrawn: ₹{amount}")
            print(f"₹{amount} withdrawn successfully.")

    def check_balance(self):
        print(f"Account Holder: {self.account_holder}")
        print(f"Account Number: {self.account_number}")
        print(f"Balance: ₹{self.__balance}")

    def transfer(self, receiver, amount):
        if amount <= 0:
            print("Amount must be greater than zero.")
        elif amount > self.__balance:
            print("Insufficient balance.")
        else:
            self.__balance -= amount
            receiver.__balance += amount

            self.transactions.append(
                f"Transferred ₹{amount} to {receiver.account_holder}"
            )

            receiver.transactions.append(
                f"Received ₹{amount} from {self.account_holder}"
            )

            print("Transfer successful.")

    def show_transactions(self):
        print("\nTransaction History:")
        if not self.transactions:
            print("No transactions found.")
        else:
            for transaction in self.transactions:
                print(transaction)


account1 = BankAccount("Ramesh", "1001", 50000)
account2 = BankAccount("Rahul", "1002", 30000)

while True:
    print("\n===== BANKING APPLICATION =====")
    print("1. Deposit")
    print("2. Withdraw")
    print("3. Check Balance")
    print("4. Transfer Money")
    print("5. Transaction History")
    print("6. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        amount = float(input("Enter deposit amount: "))
        account1.deposit(amount)

    elif choice == "2":
        amount = float(input("Enter withdrawal amount: "))
        account1.withdraw(amount)

    elif choice == "3":
        account1.check_balance()

    elif choice == "4":
        amount = float(input("Enter transfer amount: "))
        account1.transfer(account2, amount)

    elif choice == "5":
        account1.show_transactions()

    elif choice == "6":
        print("Thank you for using our bank.")
        break

    else:
        print("Invalid choice. Please try again.")

