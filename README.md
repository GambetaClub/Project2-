<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="Project2- icon"></p>

<div align="center">

# Live Chat (Project 2)

**The start of a Flask chat app with usernames and channels.**

</div>

Coursework: Project 2 of *Web Programming with Python and JavaScript*. It is unfinished: there is no messaging.

## What works

- Log in with a username only; a name already in use is rejected.
- Log out.

## What is not finished

- The channel list does not render and channels cannot be created from the form.
- `Flask-SocketIO` is in `requirements.txt`, but the app does not use it.
- Users and channels are kept in memory and reset on restart.

## How to run

```sh
pip install -r requirements.txt
python application.py
```

Then open <http://127.0.0.1:5000/login>.

## Credits

Built for the course above. The pages load Bootstrap and jQuery from CDNs.
