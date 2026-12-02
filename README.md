# Cloud-computing

A PHP website about cloud computing, with Home, About, Services and Contact pages and a contact-form handler.

## Structure

```
Cloud-computing/
└── Files/
    ├── index.php            # Home page ("Cloud Computing - Home")
    ├── about.php            # About page
    ├── services.php         # Services page
    ├── contact.php          # Contact page
    ├── submit_contact.php   # Contact-form handler
    ├── success.php          # Form-submission success page
    ├── *.css                # Page stylesheets
    └── *.jpg                # Images
```

## How to run

Serve the `Files/` directory with a PHP server, for example from inside that directory:

```bash
php -S localhost:8000
```

Then open http://localhost:8000 in a browser.
