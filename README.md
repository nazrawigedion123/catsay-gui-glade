# Catsay GUI (GTK + Glade) 🐱💬

A simple desktop application built with **Rust** and the **GTK** library, using **Glade** for the UI layout. It lets a cat "say" a custom message.

---

## Features

* **Custom Message:** Input a message that the cat will display.
* **"Is Dead" Switch:** Toggle the switch to change the cat's image between a standard cat and a "dead" cat.
* **GTK:** Uses the GTK toolkit for a native-looking graphical interface.

---

## Prerequisites

You need to have the following installed on your system:

1.  **Rust:** The Rust programming language and Cargo package manager.
2.  **GTK Development Libraries:** Since this is a GTK application, you need the necessary libraries installed for your operating system.
    * **On Debian/Ubuntu:**
        ```bash
        sudo apt install libgtk-3-dev
        ```
    * **On Fedora:**
        ```bash
        sudo dnf install gtk3-devel
        ```
    * **On macOS (using Homebrew):**
        ```bash
        brew install gtk+3
        ```

---

## How to Build and Run

1.  **Clone or set up the project structure:** Ensure your files are arranged as follows:

    ```
    .
    ├── Cargo.toml
    ├── images
    │  ├── cat_dead.png
    │  └── cat.png
    └── src
       ├── layout.glade
       └── main.rs
    ```

2.  **Build the application:** Navigate to the root directory of the project in your terminal and run:

    ```bash
    cargo build
    ```

3.  **Run the application:** After a successful build, execute the program using Cargo:

    ```bash
    cargo run
    ```

---

## Project Structure Notes

* `src/main.rs`: Contains the Rust application logic, which loads the UI from the Glade file and handles button click events.
* `src/layout.glade`: The XML file defining the user interface (windows, buttons, labels, etc.), created using the Glade visual designer.
* `images/`: Contains the image assets (`cat.png` and `cat_dead.png`) used by the application.
