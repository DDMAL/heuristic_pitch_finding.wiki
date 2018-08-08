## Installation
- Move this directory into the rodan `jobs` folder
- If it does not already exist, create a python file called `settings.py` in the rodan folder like so: `rodan_docker/rodan/code/rodan/rodan/settings.py`
- Copy and paste the contents of `settings.py.development` into `settings.py`
- Include the path to this folder in the Rodan Job Package registration in the settings.py file. This should look something like the following
``` python
RODAN_JOB_PACKAGES = (
  "rodan.jobs.heuristic-pitch-finding",
  # Paths to other jobs
)
```
- In `docker-compose.job-dev.yml`, add the following reference to volumes like so
``` python
    volumes:
     - ./jobs/heuristic-pitch-finding/rodan_job:/code/rodan/rodan/jobs/heuristic-pitch-finding
     - ./jobs/settings.py:/code/rodan/rodan/settings.py
```