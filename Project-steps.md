# Project Steps

Follow these steps to set up your KaraokeInfinity project:

## Step 1: Clone the Project

Clone the repository to your local machine:

```
git clone https://github.com/AllanViannaP/KaraokeInfinity.git
```

Make sure you're on the desired branch before proceeding.

---

## Step 2: Configure the Environment

Rename the .env.example file to .env and enter the required information in it.

> **Warning**  
> Don't forget to configure the database settings!

---

## Step 3: Install Composer Dependencies

Inside the project directory, install the required **Composer** dependencies:

```
composer install
```

---

## Step 4: Set Up the Database

First, create the database, and then run the migration:

```
php artisan migrate
```

---

## Step 5: Start the Server

To finish, start the server using the command:

```
php artisan serve
```

---

Now you're all set up! Enjoy your KaraokeInfinity experience! 🎤
