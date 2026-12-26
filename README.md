# EduChain Smart Campus

Complete web UI + DRF/JWT API for EduChain Smart Campus.

## Quick Start
```bash
python -m venv .venv
.venv\Scripts\activate      # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python scripts/setup_local.py --seed
python manage.py runserver
```

Demo logins (password `demo12345`):
- `admin` (Admin / Superuser)
- `prof_ada` (Lecturer)
- `finance1` (Finance Officer)
- `student1`, `student2`, `student3` (Students)
