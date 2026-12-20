
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define DATA_FILE "accounts.dat"
#define TEMP_FILE "temp.dat"
#define LOG_FILE "transactions.txt"

typedef struct {
    int accountNo;
    char name[50];
    float balance;
} Account;

// Search for an account
int searchAccount(int number, Account *result) {
    FILE *fp = fopen(DATA_FILE, "rb");

    if (fp == NULL)
        return 0;

    Account a;

    while (fread(&a, sizeof(Account), 1, fp) == 1) {
        if (a.accountNo == number) {
            *result = a;
            fclose(fp);
            return 1;
        }
    }

    fclose(fp);
    return 0;
}

// Record a transaction
void logTransaction(int number, const char *type, float amount) {
    FILE *fp = fopen(LOG_FILE, "a");

    if (fp == NULL)
        return;

    fprintf(fp, "Account: %d | %s: %.2f\n",
            number, type, amount);

    fclose(fp);
}

// Create a new account
void createAccount() {
    Account a, temp;

    printf("Enter Account Number: ");
    scanf("%d", &a.accountNo);

    if (searchAccount(a.accountNo, &temp)) {
        printf("Account already exists!\n");
        return;
    }

    printf("Enter Account Holder Name: ");
    scanf(" %49[^\n]", a.name);

    printf("Enter Initial Balance: ");
    scanf("%f", &a.balance);

    if (a.balance < 0) {
        printf("Invalid initial balance!\n");
        return;
    }

    FILE *fp = fopen(DATA_FILE, "ab");

    if (fp == NULL) {
        printf("File opening error!\n");
        return;
    }

    fwrite(&a, sizeof(Account), 1, fp);
    fclose(fp);

    printf("Account created successfully!\n");
}

// Display all accounts
void displayAccounts() {
    FILE *fp = fopen(DATA_FILE, "rb");

    if (fp == NULL) {
        printf("No accounts available!\n");
        return;
    }

    Account a;
    int found = 0;

    printf("\n%-15s %-25s %-12s\n",
           "Account No", "Name", "Balance");

    while (fread(&a, sizeof(Account), 1, fp) == 1) {
        printf("%-15d %-25s %.2f\n",
               a.accountNo, a.name, a.balance);
        found = 1;
    }

    if (!found)
        printf("No accounts available!\n");

    fclose(fp);
}

// Check account details
void checkBalance() {
    int number;
    Account a;

    printf("Enter Account Number: ");
    scanf("%d", &number);

    if (searchAccount(number, &a)) {
        printf("\nAccount Holder: %s\n", a.name);
        printf("Account Number: %d\n", a.accountNo);
        printf("Available Balance: %.2f\n", a.balance);
    } else {
        printf("Account not found!\n");
    }
}

// Update account balance
int updateBalance(int number, float amount, int deposit) {
    FILE *fp = fopen(DATA_FILE, "rb");

    if (fp == NULL)
        return 0;

    FILE *temp = fopen(TEMP_FILE, "wb");

    if (temp == NULL) {
        fclose(fp);
        return 0;
    }

    Account a;
    int found = 0;
    int valid = 1;

    while (fread(&a, sizeof(Account), 1, fp) == 1) {
        if (a.accountNo == number) {
            found = 1;

            if (deposit) {
                a.balance += amount;
            } else if (a.balance >= amount) {
                a.balance -= amount;
            } else {
                valid = 0;
            }
        }

        fwrite(&a, sizeof(Account), 1, temp);
    }

    fclose(fp);
    fclose(temp);

    if (!found || !valid) {
        remove(TEMP_FILE);
        return 0;
    }

    if (remove(DATA_FILE) != 0 ||
        rename(TEMP_FILE, DATA_FILE) != 0) {
        printf("Error updating account file!\n");
        return 0;
    }

    return 1;
}

// Deposit money
void depositMoney() {
    int number;
    float amount;

    printf("Enter Account Number: ");
    scanf("%d", &number);

    printf("Enter Deposit Amount: ");
    scanf("%f", &amount);

    if (amount <= 0) {
        printf("Invalid amount!\n");
        return;
    }

    if (updateBalance(number, amount, 1)) {
        logTransaction(number, "Deposit", amount);
        printf("Deposit successful!\n");
    } else {
        printf("Account not found or update failed!\n");
    }
}

// Withdraw money
void withdrawMoney() {
    int number;
    float amount;

    printf("Enter Account Number: ");
    scanf("%d", &number);

    printf("Enter Withdrawal Amount: ");
    scanf("%f", &amount);

    if (amount <= 0) {
        printf("Invalid amount!\n");
        return;
    }

    Account a;

    if (!searchAccount(number, &a)) {
        printf("Account not found!\n");
        return;
    }

    if (a.balance < amount) {
        printf("Insufficient balance!\n");
        return;
    }

    if (updateBalance(number, amount, 0)) {
        logTransaction(number, "Withdrawal", amount);
        printf("Withdrawal successful!\n");
    } else {
        printf("Transaction failed!\n");
    }
}

// Display transaction history
void transactionHistory() {
    int number, found = 0;
    char line[200];
    char search[30];

    printf("Enter Account Number: ");
    scanf("%d", &number);

    FILE *fp = fopen(LOG_FILE, "r");

    if (fp == NULL) {
        printf("No transaction history available!\n");
        return;
    }

    snprintf(search, sizeof(search), "Account: %d |", number);

    printf("\nTransaction History:\n");

    while (fgets(line, sizeof(line), fp)) {
        if (strncmp(line, search, strlen(search)) == 0) {
            printf("%s", line);
            found = 1;
        }
    }

    if (!found)
        printf("No transactions found!\n");

    fclose(fp);
}

// Close an account
void closeAccount() {
    int number, found = 0;
    Account a;

    printf("Enter Account Number: ");
    scanf("%d", &number);

    FILE *fp = fopen(DATA_FILE, "rb");

    if (fp == NULL) {
        printf("No accounts available!\n");
        return;
    }

    FILE *temp = fopen(TEMP_FILE, "wb");

    if (temp == NULL) {
        fclose(fp);
        return;
    }

    while (fread(&a, sizeof(Account), 1, fp) == 1) {
        if (a.accountNo == number) {
            found = 1;
            continue;
        }

        fwrite(&a, sizeof(Account), 1, temp);
    }

    fclose(fp);
    fclose(temp);

    if (!found) {
        remove(TEMP_FILE);
        printf("Account not found!\n");
        return;
    }

    if (remove(DATA_FILE) != 0 ||
        rename(TEMP_FILE, DATA_FILE) != 0) {
        printf("Error closing account!\n");
        return;
    }

    printf("Account closed successfully!\n");
}

// Main function
int main() {
    int choice;

    do {
        printf("\n====== BANK MANAGEMENT SYSTEM ======\n");
        printf("1. Create Account\n");
        printf("2. Display All Accounts\n");
        printf("3. Check Balance\n");
        printf("4. Deposit Money\n");
        printf("5. Withdraw Money\n");
        printf("6. Transaction History\n");
        printf("7. Close Account\n");
        printf("8. Exit\n");

        printf("\nEnter your choice: ");

        if (scanf("%d", &choice) != 1) {
            printf("Invalid input!\n");
            break;
        }

        switch (choice) {
            case 1:
                createAccount();
                break;

            case 2:
                displayAccounts();
                break;

            case 3:
                checkBalance();
                break;

            case 4:
                depositMoney();
                break;

            case 5:
                withdrawMoney();
                break;

            case 6:
                transactionHistory();
                break;

            case 7:
                closeAccount();
                break;

            case 8:
                printf("Thank you for using our bank!\n");
                break;

            default:
                printf("Invalid choice!\n");
        }

    } while (choice != 8);

    return 0;
}
