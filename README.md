# Nebula Ultimate

A Python desktop prototype for trying local AI agents through a PyQt5 interface. See the [architecture](architecture.md) or explore the [agent implementations](ai_agents/).

## Run from source

From the project root on Linux, create a virtual environment and install the dependencies. For model-backed features, start your local model server separately.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

## Develop an agent

Add a trusted Python module with a `respond(prompt)` function to `ai_agents/`. Discovery imports Python code, so review each module before adding it. Restart the application to load changes.

Run the discovery tests with `python -m unittest tests.test_dynamic_loaders`.

## Documentation

- [Onboarding Guide](onboard.md)
- [FAQ](faq.md)
- [Developer Guidelines](dev_guidelines.md)
- [Skills Reference](skills.md)
- [Changelog](changelog.md)

## Historical material

The [legacy installation page](docs/archive/legacy-install-page.html) from the earlier malformed-name repository is preserved for reference. Its download links and feature claims are historical and are not verified instructions for the current project.
