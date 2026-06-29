# Contributing to My Agent Demo

We love your input! By participating in this project you agree to abide by our code of conduct and follow these guidelines.

## How to Contribute

1. **Fork the repository**
   Click the "Fork" button at the top right of the GitHub page.

2. **Clone your fork**
   ```bash
   git clone https://github.com/yourusername/my-agent-demo.git
   cd my-agent-demo
   ```

3. **Create a new branch** for your changes:
   ```bash
   git checkout -b <branch-name>
   ```
   Use a descriptive name, e.g., `feature/add-weather-tool` or `bugfix/fix-typo`.

4. **Make your changes**
   - Follow the existing code style (PEP 8 for Python).
   - Add or update tests as needed.
   - Update documentation if you add new functionality.

5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Brief description of your changes"
   ```

6. **Push to your fork**
   ```bash
   git push origin <branch-name>
   ```

7. **Open a Pull Request**
   - Navigate to the original repository and click "New pull request".
   - Select your branch as the source and `main` as the target.
   - Fill out the PR template, describing what you changed and why.

## Code Style

- Use **black** for formatting:
  ```bash
  black .
  ```
- Run **flake8** to check for linting issues.
- Write docstrings for all public functions and classes.

## Testing

- Ensure all existing tests pass:
  ```bash
  pytest
  ```
- Add tests for new features or bug fixes.

## Reporting Issues

If you encounter a bug or have a feature request, please open an issue with:
- A clear title.
- A description of the problem.
- Steps to reproduce (if applicable).
- Expected and actual behavior.

## License

By contributing, you agree that your contributions will be licensed under the project's MIT License.
