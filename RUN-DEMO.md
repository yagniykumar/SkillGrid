# Run SkillGrid locally (Python 3.12)

    python -m venv venv
    source venv/bin/activate        # Windows: venv\Scripts\activate
    pip install -r requirements.txt
    cp .env.example .env            # Windows: copy .env.example .env
    # in .env set SECRET_KEY to a long random string
    python app.py

Open the address printed in the terminal. Check DATABASE_URL in .env if the app cannot connect.
