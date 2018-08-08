## Prereq

Before installing, ensure that the latestest version of [`rodan-docker`](https://github.com/DDMAL/rodan-docker) has been cloned locally, built, and installed.

## Installing into rodan-docker

1. Clone this directory into a new folder inside the jobs folder like so: `rodan_docker/jobs/heuristic-pitch-finding`
2. If one does not already exist, create a python file called `settings.py` in the rodan folder like so: `rodan_docker/rodan/code/rodan/rodan/settings.py`
3. Copy and paste the contents of `rodan_docker/rodan/code/settings.py.development` into `settings.py`
4. Add the path to this folder in the Rodan Job Package registration in the `settings.py` file. This should look something like the following
``` python
RODAN_JOB_PACKAGES = (
  "rodan.jobs.job1",
  "rodan.jobs.job2",
  ...,
  "rodan.jobs.heuristic-pitch-finding",
)
```
5. In `rodan_docker/docker-compose.job-dev.yml`, add the reference to volumes like so
``` python
    volumes:
     - ./jobs/settings.py:/code/rodan/rodan/settings.py
     - ./jobs/heuristic-pitch-finding/rodan_job:/code/rodan/rodan/jobs/heuristic-pitch-finding
```
 
 ## Did it work?

Open a terminal, navigate to the rodan-docker directory, and run `docker-compose -f docker-compose.yml -f docker-compose.rodan-dev.yml up`. If the job was installed correctly, rodan will migrate the changes to its job list. Simply open up any workflow within a project, add a new job, and both 'Heuristic Pitch Finding' and 'Miyao Staff Finding' should be among the jobs listed. 