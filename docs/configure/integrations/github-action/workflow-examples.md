---
sidebar_position: 4
title: Workflow Examples
description: Advanced workflow examples for the SuperQA GitHub Action
sidebar_class_name: menu__list-item--icon-github-action-examples
---

# Workflow Examples

Advanced workflow patterns and examples for the SuperQA GitHub Action.

## Basic Workflow

Simple workflow that runs on push and pull requests:

```yaml
name: SuperQA Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Run SuperQA Tests
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'ci-tests'
          wait_for_result: 'true'
```

## Matrix Strategy for Multiple Test Suites

Run different test suites in parallel:

```yaml
name: Multi-Suite Testing

on:
  push:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        test_suite: ['smoke-tests', 'regression-tests', 'api-tests']
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Run SuperQA Tests - ${{ matrix.test_suite }}
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyApp'
          test_plan_name: ${{ matrix.test_suite }}
          wait_for_result: 'true'
```

## Multi-Environment Testing

Test across different environments:

```yaml
name: Multi-Environment Tests

on:
  push:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        environment: ['staging', 'production']
        test_suite: ['smoke-tests', 'api-tests']
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Run Tests - ${{ matrix.environment }}/${{ matrix.test_suite }}
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyApp-${{ matrix.environment }}'
          test_plan_name: ${{ matrix.test_suite }}
          wait_for_result: 'true'
```

## Scheduled Testing

Run tests on a schedule:

```yaml
name: Nightly Tests

on:
  schedule:
    # Run every day at 2 AM UTC
    - cron: '0 2 * * *'
  workflow_dispatch:  # Allow manual trigger

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Run Nightly Tests
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'nightly-regression'
          wait_for_result: 'true'
```

## Conditional Execution

Run different tests based on conditions:

```yaml
name: Conditional Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:

jobs:
  smoke-tests:
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4
      - uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'smoke-tests'
          wait_for_result: 'true'
  
  full-tests:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'full-regression'
          wait_for_result: 'true'
```

## Sequential Test Execution

Run tests in sequence with dependencies:

```yaml
name: Sequential Tests

on:
  push:
    branches: [ main ]

jobs:
  smoke-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Smoke Tests
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'smoke-tests'
          wait_for_result: 'true'
  
  integration-tests:
    runs-on: ubuntu-latest
    needs: smoke-tests  # Wait for smoke tests to pass
    steps:
      - uses: actions/checkout@v4
      - name: Run Integration Tests
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'integration-tests'
          wait_for_result: 'true'
  
  e2e-tests:
    runs-on: ubuntu-latest
    needs: integration-tests  # Wait for integration tests
    steps:
      - uses: actions/checkout@v4
      - name: Run E2E Tests
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'e2e-tests'
          wait_for_result: 'true'
```

## Integration with Other Actions

Combine with other GitHub Actions:

```yaml
name: Full CI Pipeline

on:
  push:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Build application
        run: npm run build
      
      - name: Run Unit Tests
        run: npm test
      
      - name: Run SuperQA E2E Tests
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'e2e-tests'
          wait_for_result: 'true'
      
      - name: Deploy to Staging
        if: success()
        run: npm run deploy:staging
```

## Handling Test Results

Use test results in subsequent steps:

```yaml
name: Tests with Notifications

on:
  push:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run SuperQA Tests
        id: superqa
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'ci-tests'
          wait_for_result: 'true'
      
      - name: Success Notification
        if: steps.superqa.outputs.test_result == 'passed'
        run: |
          echo "✅ All tests passed!"
          # Add your notification logic here
      
      - name: Failure Notification
        if: always() && steps.superqa.outputs.test_result != 'passed'
        run: |
          echo "❌ Tests failed!"
          # Add your notification logic here
```

## Pull Request Comments

Add test results as PR comments:

```yaml
name: PR Tests with Comments

on:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
      
      - name: Run SuperQA Tests
        id: superqa
        uses: superqa-ai/superqa-githubaction@v1
        continue-on-error: true
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'pr-tests'
          wait_for_result: 'true'
      
      - name: Comment on PR
        uses: actions/github-script@v7
        with:
          script: |
            const result = '${{ steps.superqa.outputs.test_result }}';
            const emoji = result === 'passed' ? '✅' : '❌';
            const message = `${emoji} SuperQA Tests ${result === 'passed' ? 'Passed' : 'Failed'}`;
            
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.name,
              body: message
            });
```

## Retry on Failure

Automatically retry failed tests:

```yaml
name: Tests with Retry

on:
  push:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run SuperQA Tests (Attempt 1)
        id: test1
        uses: superqa-ai/superqa-githubaction@v1
        continue-on-error: true
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'flaky-tests'
          wait_for_result: 'true'
      
      - name: Retry on Failure
        if: steps.test1.outcome == 'failure'
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: 'MyProject'
          test_plan_name: 'flaky-tests'
          wait_for_result: 'true'
```

## Manual Workflow Dispatch

Allow manual triggering with inputs:

```yaml
name: Manual Test Execution

on:
  workflow_dispatch:
    inputs:
      project_name:
        description: 'SuperQA Project Name'
        required: true
        default: 'MyProject'
      test_plan_name:
        description: 'Test Plan Name'
        required: true
        default: 'ci-tests'

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run SuperQA Tests
        uses: superqa-ai/superqa-githubaction@v1
        with:
          api_key: ${{ secrets.SUPERQA_API_KEY }}
          project_name: ${{ github.event.inputs.project_name }}
          test_plan_name: ${{ github.event.inputs.test_plan_name }}
          wait_for_result: 'true'
```

## Next Steps

- [Configuration](./configuration.md) - Learn about all configuration options
- [Troubleshooting](./troubleshooting.md) - Common issues and solutions
