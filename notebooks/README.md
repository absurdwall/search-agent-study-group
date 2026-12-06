# PyData workshop notebooks

Run these notebooks in order from JupyterLab on the workshop Hub:

1. [ADK Fundamentals](01_adk_fundamentals.ipynb)
2. [Order Agent with Local Tools](02_order_agent_local_tools.ipynb)
3. [Order Agent Optimizations](03_order_agent_optimizations.ipynb)
4. [Agent Design Architectures](04_agent_design_architectures.ipynb)

The hosted Python 3.12 environment preinstalls `requirements.txt`. The instructor
configures the OpenRouter model credential and Phoenix MEMBER writer key outside
the notebook. Local users can start from the repository's `.env.example` and
install these requirements in their own environment. Never paste credentials
into notebook cells or outputs.

Open [the HTTPS Phoenix viewer](https://phoenix.np-training.dev) with the shared
viewer login supplied by the instructor; attendees do not sign up. New agent
runs display links to their exact traces. Hub usernames organize trace projects,
and the shared viewer can read the whole class's synthetic workshop data.

Saved lesson outputs and screenshots are historical examples. Updating the
endpoint does not transfer those older traces; execute a cell to create a new
trace in the current service.
