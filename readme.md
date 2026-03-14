# SDLC Assignment - Smart-Attend App


## About This Project

Smart-Attend is a mobile app idea for universities where students get their attendance marked automatically using geo-fencing. Basically, when you walk into the classroom, the app knows you're there and marks you present. Simple enough, right?

But then halfway through building it, the Dean said we also need Face ID verification because students were getting their friends to carry their phones to class (proxy attendance). So that threw a wrench into everything, and this repo documents how we handled that situation.

---

## What's in This Repo

- `analysis.pdf` - Why using Waterfall would have been a disaster for this project and how we switched to Scrum and broke things into 2 sprints
- `sprint_01_backlog.csv` - The actual sprint backlog for Sprint 1 (open in Excel or Google Sheets)
- `sprint_02_backlog.csv` - Sprint backlog for Sprint 2 with Face ID and refinements
- `readme.md` - covers why CI/CD matters here

---

## Why We Need CI/CD for This Project

So the assignment asks about CI/CD (Continuous Integration / Continuous Deployment), and honestly it makes a lot of sense for a project like this. Let me explain -

### What Even is CI/CD?

**CI (Continuous Integration)** is basically this - every time a developer pushes code, it gets automatically built and tested. So if someone breaks something, we know right away instead of finding out 3 weeks later.

**CD (Continuous Deployment)** takes it further. Once the code passes all the tests, it gets automatically shipped to users. No waiting around for someone to manually deploy it.

### Why This Matters for Smart-Attend

Since we're working in 2-week sprints, we need to push updates to students pretty frequently. Here's why CI/CD helps:

1. **We ship faster** - After Sprint 1, the MVP goes out to students automatically. After Sprint 2, the Face ID update goes out the same way. No delays from manual deployments

2. **We catch bugs early** - The geo-fencing code and the Face ID code are being written by different developers. CI runs tests every time someone pushes, so if the two modules don't play well together, we find out immediately

3. **We can roll back if something breaks** - Say the Face ID feature crashes on older phones. With CD, we can quickly roll back to the previous version while we fix the issue. Students aren't stuck with a broken app

4. **Everyone works on the same setup** - The CI pipeline builds and tests everything in a consistent environment. This avoids the classic "it works on my laptop" problem

5. **Feedback comes in fast** - Students use the Sprint 1 version, report bugs or suggest changes, and we can push fixes within hours instead of waiting for the next big release

### How the Pipeline Would Actually Work

A developer pushes code to GitHub, and then:

1. GitHub Actions picks it up and runs linting and unit tests
2. If everything passes, it builds the APK
3. The build gets deployed to a staging/test environment first
4. If staging looks good, it pushes to production
5. Students get the update on their phones

