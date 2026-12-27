# Learner Guide — Start Here

Welcome! This page explains how to use the course as a learner. You do **not** need to understand GitHub workflows or maintain the course's internal progress files to begin learning.

## 1. Understand the learning flow

Follow this path for each module:

1. Open the [course roadmap](ROADMAP.md) and choose a module.
2. Open that module's README. It explains the goals and links to the lessons.
3. Follow the lesson pages in order. Each lesson teaches the concepts, introduces new terms, and tells you which resources to use.
4. When a lesson says **Hands-on begins here**, open its notebook and work through it.
5. Experiment with the code, write down what you learned, and save your work in your own copy of the repository.

You generally do **not** need to read the course-level implementation index or a long implementation guide before starting. A lesson links you to the exact notebook and implementation specification when you need them.

## 2. Fork the repository so you can save your work

We recommend making your own copy because the course is hands-on: you will run notebooks, change parameters, add experiments and record observations.

1. Sign in to GitHub and open the [LearnAI repository](https://github.com/praveens96/learnai).
2. Select **Fork** near the top-right of the repository page. Create the fork under your own GitHub account.
3. Clone your fork to your computer. Replace `YOUR_GITHUB_USERNAME` with your GitHub username:

   ```bash
   git clone https://github.com/YOUR_GITHUB_USERNAME/learnai.git
   cd learnai
   ```

4. Open the folder in VS Code, or use the terminal and JupyterLab as described below.
5. Commit your notebook changes and notes to **your fork**. You do not need to request access to or push changes to the original course repository.

You can still read the lessons directly on GitHub without forking. Forking is recommended when you want to execute the work and keep your results.

## 3. Set up the first two notebooks

The first two pilot notebooks use Python and NumPy. You do not need to install the full toolchain for all ten modules at once; later modules will list their own additional dependencies.

### macOS with uv (recommended)

Install JupyterLab once as a command-line tool:

```bash
uv tool install jupyterlab --with pip
```

That creates an isolated JupyterLab tool environment. It does not install NumPy or other notebook libraries into your course project, so create a separate project environment for the notebook kernel.

From the repository folder:

```bash
uv venv --python 3.13
uv pip install --python .venv/bin/python numpy ipykernel
.venv/bin/python -m ipykernel install --user --name learnai --display-name "Python (learnai)"
```

Launch JupyterLab from the repository folder:

```bash
jupyter-lab
```

JupyterLab opens the folder you launched it from. In its file browser, open `course/modules/01-foundations/notebooks` and select the notebook. Then select **Python (learnai)** as its kernel if it is not selected automatically. Run the current cell with **Shift + Enter**. The kernel uses the project's `.venv`, where NumPy is installed.

If macOS says `jupyter: command not found`, add uv's tool executable directory to your shell path and open a new Terminal window:

```bash
uv tool update-shell
```

You can check that the command is available with `jupyter-lab --version`.

### Alternative: standard Python venv

If you are not using uv, create and activate a virtual environment:

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**
```powershell
python -m venv .venv
.venv\\Scripts\\Activate.ps1
```

Install the packages and launch JupyterLab:

```bash
python -m pip install --upgrade pip
python -m pip install numpy jupyterlab ipykernel
python -m ipykernel install --user --name learnai --display-name "Python (learnai)"
jupyter-lab
```

**Note:** GitHub can display an `.ipynb` notebook, but the displayed page is not an execution environment. Run the notebook locally in JupyterLab or VS Code to change code and preserve outputs.

## 4. How to study each lesson

Use a simple learning loop:

- Read the lesson's explanation first. Make sure the new vocabulary makes sense.
- Follow the resource guidance. If a lesson says to watch a video from the beginning, do that before jumping to a timestamp.
- Before running a notebook cell, predict what it will do.
- Run it and compare the result with the expected output.
- Change one thing at a time and observe what happens.
- Add your own Markdown notes or experiments to the notebook.
- Save your work in your fork. A small Git commit after each lesson is a useful checkpoint.

Do not worry about completing a module on its planned calendar date. Understanding and being able to explain the work matter more than speed.

## 5. Where to begin now

The first two lessons are the current pilot:

1. [Module 1 — Neural Networks and LLM Foundations](modules/01-foundations/README.md)
2. [Lesson 01 — Understand a Neuron](modules/01-foundations/lessons/01-neuron/README.md)
3. [Lesson 02 — From One Neuron to a Network](modules/01-foundations/lessons/02-forward-propagation/README.md)

Start at Lesson 01, then follow the hands-on links inside each lesson. The roadmap links to all ten module overview pages, but detailed learner-facing lessons are being published module by module.

## 6. Optional: track your own progress

You do not need to update any status files in the original repository.

For personal tracking, keep a short `MY_PROGRESS.md` file in your fork with:
- the lesson you completed;
- the notebook you ran;
- experiments you tried;
- questions or concepts you still need to revisit.

You can also record notes directly in the notebooks. Keep your learning record in your fork so it stays personal to you.

## Course navigation

- [30-week roadmap](ROADMAP.md)
- [Master implementation index](IMPLEMENTATION_GUIDE.md)
- [Module 1 landing page](modules/01-foundations/README.md)

## A note about repository status files

Files named `CURRENT.md`, `COURSE_PROGRESS.md` and `docs/progress-log.md` are **course-maintainer records**. They track curriculum design, review and publishing work. They are not learner resume instructions and you can ignore them while taking the course.
