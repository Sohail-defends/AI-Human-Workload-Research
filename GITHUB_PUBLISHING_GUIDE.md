# Publishing this research project on GitHub

## Repository settings

- **Repository name:** `AI-Human-Workload-Research`
- **Suggested description:** Independent research on AI productivity, verification burden, software maintenance and SOC alert triage.
- **Visibility:** Public, if you are comfortable making the paper and research notes public.
- **README:** Do not generate a second README when creating the repository; this package already includes one.

## Upload using the GitHub website

1. Sign in to GitHub and create a new repository named `AI-Human-Workload-Research`.
2. Extract the ZIP file on your computer.
3. Open the new repository and choose **Add file → Upload files**.
4. Upload the extracted project contents, including the `assets`, `methodology`, `references` and `research` folders.
5. Use a commit message such as: `Add independent research paper on AI verification workload`.
6. Open `Research_Paper.pdf` on GitHub to confirm it displays correctly. Check that the three figures appear in the README.

## Upload using Git

Run these commands from inside the extracted project folder after creating the empty GitHub repository:

```bash
git init
git add .
git commit -m "Add independent research paper on AI verification workload"
git branch -M main
git remote add origin https://github.com/Sohail-defends/AI-Human-Workload-Research.git
git push -u origin main
```

If your GitHub username or repository name differs, replace the remote URL with your repository's URL.

## Before publishing

- Read the paper and confirm that its arguments represent your own view.
- Open the source register and check any reference you plan to discuss publicly.
- Keep the AI-use disclosure. Do not describe this as peer-reviewed or as an original experiment; it is a literature-based independent research paper.
- No third-party article figures are included. The three diagrams in `assets/` were created for this project.
