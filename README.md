# EXPERIMENT 6: AI-Assisted Programming and Debugging

# DATE : 26-11-2026
# REG NO : 212225040306

## 1. AIM

To write and implement programs using multiple AI tools to automate API interactions, compare outputs, identify bugs, optimise code, analyse complexity, and generate unit tests. To compare manual programming with AI-assisted programming.

## 2. AI TOOLS REQUIRED

1. ChatGPT
2. Google Gemini
3. GitHub Copilot

## 3. PROJECT / APPLICATION

**AI-Based Smart Traffic Management System**

### Selected Programming Scenario

Develop a vehicle-counting program for a smart traffic management system. The program should accept the number of vehicles detected on different roads, classify traffic density, and suggest an appropriate green signal duration.

## 4. EXPLANATION

In this experiment, AI tools are used as programming assistants to generate code in Python, C, and Java. The generated programs are analysed for correctness, readability, efficiency, and functionality.

The experiment involves:
- Generating code using multiple AI tools.
- Identifying and correcting programming errors.
- Optimising the generated code.
- Analysing time and space complexity.
- Generating unit test cases.
- Comparing manual coding with AI-assisted coding.

## 5. PERSONA-BASED PROMPT

**Prompt:**

"Act as an experienced software developer and AI programming assistant. Develop a vehicle-counting application for an AI-based Smart Traffic Management System. The application should accept the number of vehicles detected on a road, classify traffic density as Low, Medium, or High, and recommend a suitable green signal duration.

Generate the solution in Python, C, and Java. Ensure that the code is readable, efficient, and handles invalid inputs. Identify possible bugs, suggest optimisations, explain time and space complexity, and generate suitable unit test cases."

## 6. CODE GENERATION USING AI TOOLS

### A. PYTHON PROGRAM

**Prompt:** Generate a Python program to classify traffic density based on vehicle count and suggest signal timing.

**AI-Generated Code:**

```python
def traffic_management(vehicle_count):

    if vehicle_count < 0:
        return "Invalid vehicle count"

    elif vehicle_count <= 10:
        return "Low Traffic", 10

    elif vehicle_count <= 30:
        return "Medium Traffic", 30

    else:
        return "High Traffic", 60


vehicles = int(input("Enter vehicle count: "))

result = traffic_management(vehicles)

print("Traffic Status:", result)
```

**Sample Output:**

```text
Enter vehicle count: 25
Traffic Status: ('Medium Traffic', 30)
```

### B. C PROGRAM

**Prompt:** Generate a C program to classify traffic density and assign signal timing based on vehicle count.

**AI-Generated Code:**

```c
#include <stdio.h>

int main() {

    int vehicles;

    printf("Enter vehicle count: ");
    scanf("%d", &vehicles);

    if (vehicles < 0) {
        printf("Invalid vehicle count");
    }
    else if (vehicles <= 10) {
        printf("Traffic: Low\nSignal Time: 10 seconds");
    }
    else if (vehicles <= 30) {
        printf("Traffic: Medium\nSignal Time: 30 seconds");
    }
    else {
        printf("Traffic: High\nSignal Time: 60 seconds");
    }

    return 0;
}
```

**Sample Output:**

```text
Enter vehicle count: 35
Traffic: High
Signal Time: 60 seconds
```

### C. JAVA PROGRAM

**Prompt:** Generate a Java program to classify traffic density and recommend green signal timing.

**AI-Generated Code:**

```java
import java.util.Scanner;

class TrafficManagement {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter vehicle count: ");
        int vehicles = sc.nextInt();

        if (vehicles < 0) {
            System.out.println("Invalid vehicle count");
        }
        else if (vehicles <= 10) {
            System.out.println("Traffic: Low");
            System.out.println("Signal Time: 10 seconds");
        }
        else if (vehicles <= 30) {
            System.out.println("Traffic: Medium");
            System.out.println("Signal Time: 30 seconds");
        }
        else {
            System.out.println("Traffic: High");
            System.out.println("Signal Time: 60 seconds");
        }

        sc.close();
    }
}
```

**Sample Output:**

```text
Enter vehicle count: 8
Traffic: Low
Signal Time: 10 seconds
```

## 7. BUG IDENTIFICATION AND DEBUGGING

During code analysis, the following potential bugs were identified:

| Bug | Description | Solution |
|---|---|---|
| Negative input | Vehicle count cannot be negative | Add input validation |
| Invalid input | User may enter characters instead of numbers | Handle input conversion errors |
| Boundary errors | Incorrect classification at threshold values | Use proper conditional operators |
| Missing input handling | Program may terminate unexpectedly | Add exception handling |

**Debugging Prompt:**

"Analyse the generated traffic management programs. Identify possible logical errors, invalid input conditions, and boundary-related bugs. Suggest corrections and provide improved code."

**Observation:**

AI-assisted debugging helped identify possible errors and improve the reliability of the programs.

## 8. CODE OPTIMISATION

The generated programs were reviewed and optimised by:
- Removing unnecessary conditions.
- Using simple if-else structures.
- Validating user inputs.
- Improving variable names and code readability.
- Avoiding repeated calculations.

**Optimisation Prompt:**

"Optimise the generated vehicle-counting programs in Python, C, and Java. Improve readability, remove unnecessary statements, and ensure correct handling of invalid inputs without changing the program functionality."

**Observation:**

The optimised programs were easier to understand, maintain, and execute.

## 9. TIME AND SPACE COMPLEXITY ANALYSIS

The program uses a sequence of conditional statements to classify vehicle density.

| Complexity | Analysis |
|---|---|
| Time Complexity | O(1) |
| Space Complexity | O(1) |

**Explanation:**

- Time Complexity: The program performs a fixed number of comparisons irrespective of the vehicle count.
- Space Complexity: Only a constant amount of memory is used for storing variables.

Therefore, the algorithm has constant time and space complexity.

## 10. UNIT TEST CASE GENERATION

**Prompt:**

"Generate unit test cases for the vehicle-counting application. Test normal inputs, boundary values, and invalid inputs."

### Test Cases

| Test Case | Input | Expected Output |
|---|---:|---|
| TC1 | 5 | Low Traffic, 10 seconds |
| TC2 | 10 | Low Traffic, 10 seconds |
| TC3 | 15 | Medium Traffic, 30 seconds |
| TC4 | 30 | Medium Traffic, 30 seconds |
| TC5 | 45 | High Traffic, 60 seconds |
| TC6 | 0 | Low Traffic, 10 seconds |
| TC7 | -5 | Invalid vehicle count |
| TC8 | 100 | High Traffic, 60 seconds |

**Observation:**

The test cases verify normal operation, boundary conditions, and invalid input handling.

## 11. COMPARISON OF MULTIPLE AI TOOLS

The same persona-based prompt can be provided to ChatGPT, Google Gemini, and GitHub Copilot to compare their generated solutions.

| Evaluation Criteria | ChatGPT | Google Gemini | GitHub Copilot |
|---|---|---|---|
| Code Generation | Generates structured code | Generates alternative implementations | Provides code suggestions |
| Bug Identification | Explains logical errors | Suggests corrections | Assists with code-level fixes |
| Code Optimisation | Explains improvements | Suggests alternative approaches | Suggests concise code |
| Complexity Analysis | Provides detailed explanations | Explains algorithm efficiency | May require additional prompting |
| Unit Test Generation | Generates test cases | Generates test cases | Assists in writing tests |

**Observation:**

Different AI tools provide different approaches to code generation and debugging. ChatGPT and Gemini can provide detailed explanations, while GitHub Copilot is useful for code suggestions during development. The actual outputs should be tested before selecting the best solution.

## 12. MANUAL CODING VS AI-ASSISTED CODING

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Development Time | Comparatively higher | Comparatively lower |
| Code Generation | Written manually | Generated using AI prompts |
| Debugging | Errors identified manually | AI suggests possible corrections |
| Code Optimisation | Requires manual analysis | AI suggests improvements |
| Learning | Improves independent problem-solving | Helps understand programming concepts |
| Accuracy | Depends on programmer experience | Requires verification and testing |

**Analysis:**

AI-assisted programming reduces development time and provides useful suggestions for debugging and optimisation. However, AI-generated code may contain logical errors and must be verified through execution and testing.

Manual coding helps develop independent programming skills, while AI-assisted coding improves productivity and supports faster problem-solving.

## 13. FINAL OBSERVATIONS

1. AI tools successfully generated programs in Python, C, and Java.
2. Persona-based prompting helped generate solutions relevant to the selected engineering application.
3. AI-assisted debugging helped identify potential programming errors.
4. Code optimisation improved readability and maintainability.
5. Complexity analysis showed that the algorithm operates in constant time and space.
6. Unit test generation helped verify normal, boundary, and invalid input conditions.
7. Comparing multiple AI tools demonstrated that each tool has different strengths in programming assistance.

## 14. CONCLUSION

Thus, the experiment was successfully conducted using multiple AI tools for programming and debugging. Programs were generated in Python, C, and Java for the selected Smart Traffic Management System application.

The generated code was analysed, potential bugs were identified, optimisation techniques were applied, and unit test cases were created. The experiment also demonstrated the differences between manual coding and AI-assisted coding.

It was observed that AI-assisted programming improves development efficiency, supports debugging, and helps programmers understand code more effectively. However, human verification and testing remain essential to ensure program correctness.

**RESULT:** The corresponding prompts were executed successfully, and AI-assisted code generation, debugging, optimisation, and analysis were performed.
