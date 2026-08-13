# MLH Global Hack Week — Codespaces Development Environment

This repository includes a ready-to-use GitHub Codespaces / Devcontainer setup tailored for ML projects during MLH Global Hack Week.

Features
- Instant cloud-based VS Code development (Python 3.11 + Node tooling)
- Recommended VS Code extensions (Python, Pylance, Jupyter)
- Forwarded ports for Jupyter (8888) and TensorBoard (6006)
- Bootstrap script to create a venv and install Python dependencies
- Example GitHub Actions workflow to build/publish a prebuilt devcontainer image (optional)

Quick start
1. Open this repo in GitHub and click "Code" → "Open with Codespaces" → "New codespace".
2. Codespaces will build the devcontainer. On first run the post-create script will run:
   ./scripts/bootstrap.sh
3. After the bootstrap finishes:
   - Activate the venv: source .venv/bin/activate
   - Start a notebook: jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --allow-root

Notes and recommendations
- If you plan to use GPU-based packages (PyTorch with CUDA), configure a GPU-enabled Codespace or use a remote VM and adjust the Dockerfile and requirements accordingly.
- Large packages (torch, tensorflow) are often better installed in a cached image or by users selectively to avoid long build times.
- To publish a prebuilt devcontainer image to GHCR, see .github/workflows/codespaces-image.yml (you’ll need a PAT with package write permissions).

Want me to commit these files for you? Provide the repository full name (owner/repo) and confirm I may write to it.
