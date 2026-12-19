# Enterprise Cloud Dashboard – Resource Management Edition

A Flask academic prototype for the BIT35103 Cloud Computing project.

## What's new
- Added `/resource-management`, an interactive workload and resource-allocation simulator.
- Select Low, Medium, High or Peak traffic to see illustrative CPU/memory utilization, recommended application instances, compute allocation and a relative energy-footprint index.
- Added Resource Management to the navigation menu.
- Existing dashboard, servers, alerts, backups, costs, downtime and future-development pages are retained.

## Important simulation limitations
The Resource Management page is an educational simulation. Its figures are illustrative, not live CPU/RAM metrics. It does not control Render, AWS, or any actual cloud resources. The energy-footprint index is a relative indicator, not measured electricity use or carbon emissions. Real auto-scaling requires infrastructure configuration, monitoring, health checks, scaling policies and load testing.

## Run locally
Requirements: Python 3.10+.

```bash
python -m venv .venv
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000.

## Pages
- `/` – Dashboard
- `/servers` – Server records
- `/alerts` – Security alerts
- `/backups` – Backup records
- `/costs` – Estimated cloud expenses
- `/downtime` – Downtime incidents
- `/future-developments` – Proposed future enhancements
- `/resource-management` – Interactive resource-management simulation

## Deployment notes
The included `Procfile` runs `gunicorn app:app`. Set a strong `SECRET_KEY` in the hosting platform's environment variables.

The default database is SQLite for a simple demonstration. SQLite files on many cloud application filesystems may be ephemeral and are not suitable for reliable multi-instance production use. For a persistent multi-instance AWS deployment, configure a managed database such as Amazon RDS and set `DATABASE_URL` accordingly. Do not commit secrets or `.env` files to GitHub.

### AWS option
A straightforward AWS route for this Flask project is Elastic Beanstalk with the Python platform and the included Procfile. Upload the project folder as a ZIP (the ZIP root should contain `app.py`, `requirements.txt`, and `Procfile`, not an extra enclosing folder). Start with a single instance for a classroom demo; configure RDS and appropriate scaling only if required and within your budget. AWS resources can incur charges—review the estimate and clean up the environment and database when finished.
