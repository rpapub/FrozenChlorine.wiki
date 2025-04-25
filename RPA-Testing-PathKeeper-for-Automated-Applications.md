# PathKeeper


## Summary

**PathKeeper** is a concept for designing lightweight, standalone UiPath workflows that serve as "canary tests" to pre-validate the readiness of user interface elements before executing main automation routines. By verifying that critical selectors are functional and the target application is responsive, PathKeepers help detect UI-level failures early, increasing reliability across environments and deployments.

![](./PathKeeper__FrozenChlorine__Highlight__animated__en__1600x900.gif)

## Concept & Background

The idea of a **PathKeeper** is inspired by the *canary testing* strategy used in microservice deployments, where a small portion of the system is exposed to new changes to detect failures early -- before a full rollout. In the world of **Robotic Process Automation (RPA)**, this approach is especially relevant due to the heavy reliance on third-party graphical user interfaces (GUIs), such as web portals or legacy desktop applications. Unlike traditional software systems that can be tested via APIs, RPA robots interact with UI elements, which are inherently fragile and prone to failure from layout changes, load delays, or selector inconsistencies. A PathKeeper addresses this challenge by proactively validating critical UI components through activities like `Highlight`, acting as an early warning system before executing more complex or time-consuming end-to-end workflows. This helps teams catch environment issues or broken selectors before they impact production automations.

## What is a PathKeeper?

A **PathKeeper** is a specialized type of UiPath workflow designed to act as a lightweight pre-check for UI readiness. It is not part of the core business automation logic but serves as a standalone test that can be executed independently or as part of a test case. Its primary behavior is to ensure that essential UI elements are present and functioning correctly before the main automation runs.

#### 🔧 Key Tasks:
- **Opens the target application** using an `ApplicationCard` or equivalent launcher.
- **Uses the `Highlight` or other read-only activity** from the Object Repository to visually confirm the presence of UI elements without interacting with them.
- **Fails fast** if any selector is broken, misconfigured, or if an expected element cannot be detected -- immediately signaling a problem with the environment or deployment.
- Uses minimal write operations, focusing on read-only checks to avoid side effects or data changes in the target application, and to reduce the dependency from data in the application.


## Technical Design

PathKeepers are enabled by **UiPath Studio’s support for multiple entry points**, which allows a single automation project to define several workflows that can be triggered independently. In a typical setup, the main business process (e.g., `StandardCalculator.xaml`) and the PathKeeper workflow (e.g., `PathKeeper.xaml`) coexist in the same project. This design allows PathKeepers to be executed directly -- either manually, via Orchestrator, or through automated test cases -- without interfering with the primary automation logic.

The entry points are defined in the `project.json` file under the `entryPoints` section. For example:

```json
"entryPoints": [
  {
    "filePath": "StandardCalculator.xaml",
    "input": [...],
    "output": [...]
  },
  {
    "filePath": "PathKeeper.xaml",
    "input": [...],
    "output": []
  }
]
```

This modular approach makes it easy to integrate PathKeepers into deployment pipelines or validation routines, ensuring early detection of UI-related issues without duplicating logic across multiple projects.


## Implementation Example

A concrete implementation of the PathKeeper concept can be found in the open-source UiPath project **[FrozenChlorine](https://github.com/rpapub/FrozenChlorine)**. This project automates interactions with the Windows Calculator app and includes a dedicated `PathKeeper.xaml` workflow designed to verify that key calculator UI elements are present and accessible.

In this setup:
- The **PathKeeper** runs independently of the main workflow and is listed as a separate entry point in the `project.json`.
- It is also executable as a **UiPath Test Case**, making it suitable for integration into CI/CD pipelines or Orchestrator test sets.
- The workflow uses `ApplicationCard` containers to attach to the calculator and `Highlight` activities from the Object Repository to check the presence of digit and operator buttons.

This demonstrates how a PathKeeper can be deployed alongside production automations to ensure environmental readiness with minimal overhead.


## PathKeeper Structure and Implementation

The logic of a PathKeeper is straightforward: initialize the environment, attach to the application, and verify the presence of key UI elements using `Highlight` activities. The pseudocode below captures this high-level behavior in a readable, platform-agnostic format:

```pseudocode
BEGIN PathKeeper.xaml
  INPUT:
    - DecimalSeparator (String)
    - ConfigFile (String)
  OUTPUT:
    - IsSuccessful (Boolean)

  MAIN SEQUENCE:
    - CALL Workflow: "Process\Initialization.xaml"

    SEQUENCE "Do Get Mode":
      - ApplicationCard (Attach to Calculator or App)
      - LOG: "INFO CalculatorMode"

    SEQUENCE "Do Highlight Numbers":
      - ApplicationCard
        - Highlight 'Number0Zero'
        - Highlight 'Number1One'
        - Highlight 'Number2Two'
        - Highlight 'Number3Three'
        - Highlight 'Number4Four'
        - [More highlight activities go here]

    SEQUENCE "Do Highlight Operators":
      - ApplicationCard
        - Highlight 'StandardOperatorPlus'
        - [More highlight activities go here]

    - ASSIGN: IsSuccessful = True
    - CALL Workflow: "Process\Teardown.xaml"
END
```

The following image shows the actual implementation of PathKeeper.xaml as seen in UiPath Studio.

![](./PathKeeper__FrozenChlorine__Workflow__001_en_1487x3311.png)

Figure: Full implementation of PathKeeper.xaml in UiPath Studio Designer


Derived from the concept of "canaries" in microservice deployment strategies, a UiPath workflow acts as a proactive validation tool for UI elements, typically from a dependency on a Object Repository library.

The PathKeeper will
- open the target application
- use the "Highlight" activity on a range of elements
- fail if an element is not detected


## Test Strategy Context

In traditional software development, the **Test Pyramid** guides teams to structure their test coverage efficiently: a broad base of fast, isolated **unit tests**, a middle layer of **integration/system tests**, and a narrow top of slower, fragile **end-to-end (E2E)** tests. This principle helps optimize speed, reliability, and maintainability of testing suites.

In **Robotic Process Automation (RPA)**, however, the testing pyramid becomes skewed. Since RPA often interacts directly with third-party graphical interfaces rather than APIs or business logic, E2E tests are more frequent and critical -- but also more brittle and slow. Robots depend on stable UI elements, which are easily disrupted by layout changes, latency, or selector issues.

This is where a **PathKeeper** fits in: it provides a **lightweight pre-validation layer** that runs before full E2E execution. While it technically operates on the UI level, it is far less complex and intrusive than full process automation. It acts as a **“canary” test** -- a fast, minimal probe to confirm that selectors are valid and the application is ready. This helps shift failure detection earlier in the pipeline and protects the more complex, business-critical automations from false starts due to environment instability.

![PathKeeper as a concept highly suggest to separate testing of RPA code from the testing of selectors](./UiPath-Studio-testing__slide__3rd-party-dependency-with-GUI__001__en__1600x900.png)


## Usage Tips

To get the most out of the PathKeeper concept, consider the following best practices for integration, deployment, and maintainability:

- ✅ **Use as a Preflight Check**  
  Schedule the PathKeeper to run before critical workflows in **UiPath Orchestrator**. This allows you to detect selector or UI issues early -- before the main process starts and potentially fails mid-run.

- 🧪 **Integrate as a Test Case**  
  Include the PathKeeper in your **UiPath Test Suite** (Studio Pro or Test Manager). Automating the validation of UI readiness as a test case makes it part of your quality gate in CI/CD pipelines.

- ♻️ **Reuse via Object Repository**  
  Centralize UI element references using the **Object Repository**. This ensures the PathKeeper uses the same selectors as your production workflows, reducing duplication and improving accuracy.

- 📉 **Fail Fast, Fail Clearly**  
  Keep the logic minimal and focused on failure detection. If any element is not found, the workflow should clearly indicate what failed, preferably via logs or screenshots.

- ⚙️ **Match Environments**  
  Run the PathKeeper in the **same environment** (machine, VM, resolution, DPI) as your production robot. This avoids false positives or mismatches in UI detection.

- 🧩 **Complement, Don’t Replace**  
  A PathKeeper is not a full test suite -- it complements existing unit and integration tests. Use it to catch UI-level regressions, not to validate business logic or data.

These tips help ensure that your PathKeeper is both reliable and low-maintenance -- delivering value without adding overhead.


## References

- Author: Christian Prior-Mamulyan  
- Email: [cprior@gmail.com](mailto:cprior@gmail.com)  
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)  
- Repo: [github.com/rpapub/FrozenChlorine](https://github.com/rpapub/FrozenChlorine)

The PathKeeper visualization: [![](./PathKeeper__FrozenChlorine__Highlight__001__en__1600x900.png)](./PathKeeper__FrozenChlorine__Highlight__001__en__1600x900.png)

<!--
```json
{
  "name": "FrozenChlorine",
  "description": "RPA UiPath process automating the Windows Calculator App",
  "main": "StandardCalculator.xaml",
  "dependencies": {
    "LuckyLawrencium": "0.2.0",
    "UiPath.Testing.Activities": "[24.4.0-preview]",
    …
  },
  …
  "expressionLanguage": "VisualBasic",
  "entryPoints": [
    {
      "filePath": "StandardCalculator.xaml",
      "uniqueId": "2d8020ee-2064-405a-a8da-392bd5a244fd",
      "input": [
  …
      ],
      "output": [
  …
      ]
    },
    {
      "filePath": "PathKeeper.xaml",
      "uniqueId": "21b19605-b935-487b-b829-06fdb3ae9a19",
      "input": [
  …
      ],
      "output": []
    }
  ],
  …
  "targetFramework": "Windows"
}
```
-->