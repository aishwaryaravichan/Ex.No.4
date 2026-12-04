# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE:  4.12.26                                                                          
### REGISTER NUMBER : 212225040013
### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 

###EXPLANATION

Use Case: IoT-Based Smart Irrigation System

Agriculture requires proper water management to improve crop growth and productivity. Traditional irrigation methods often waste water because farmers may not know the exact moisture level of the soil.

An IoT-based smart irrigation system uses soil moisture sensors, temperature sensors, water pumps, and microcontrollers to monitor field conditions and control water supply automatically.

Main Objectives

Monitor soil moisture levels in real time.

Reduce unnecessary water usage.

Automatically control water pumps.

Improve crop growth and productivity.

Reduce manual work for farmers.

Provide efficient water management.

PROCEDURE

Step 1: Define the Scenario and Use Case

Scenario: A farmer wants to implement an IoT-based smart irrigation system to monitor soil moisture, control water supply automatically, reduce water wastage, and improve crop productivity.

Target Audience: Farmers, agricultural engineers, and smart farming developers.

Step 2: Identify Prompt Patterns for Each Design Aspect

1. Zero-shot Prompting

Definition: Zero-shot prompting is a technique where an AI model is given a task without providing any examples.

Prompt:

Explain how an IoT-based smart irrigation system works. Describe how soil moisture sensors monitor soil conditions, how water pumps are controlled automatically, and how the system reduces water wastage.

OUTPUT:

An IoT-based smart irrigation system uses soil moisture sensors to measure the water content in the soil. The sensor sends the collected information to a microcontroller such as Arduino or ESP32.

When the soil moisture level becomes low, the controller automatically switches ON the water pump. When sufficient moisture is reached, the pump switches OFF.

This system helps farmers save water, reduce manual work, and maintain proper soil moisture for healthy crop growth.

2. Few-shot Prompting

Definition: Few-shot prompting provides a few examples to the AI model before asking it to perform a similar task.

Prompt:

Identify the agricultural problem and suggest an IoT-based solution using the following examples.

Example 1:

Problem: Low soil moisture.

Solution: Install soil moisture sensors to detect dry soil and automatically activate the water pump.

Example 2:

Problem: Excessive water usage.

Solution: Use automatic irrigation controllers to supply water only when required.

Now answer:

Problem: Farmers are unable to monitor soil moisture levels regularly.

Suggest an appropriate IoT-based solution.

OUTPUT:

Solution: Install IoT-based soil moisture sensors in agricultural fields. These sensors continuously measure the moisture content of the soil and send the information to a microcontroller.

The controller analyzes the moisture level and automatically operates the water pump when the soil becomes dry. This helps farmers monitor soil conditions and provide water whenever necessary.

3. Chain of Thought Prompting

Definition: Chain of Thought prompting encourages the AI model to solve a complex problem through logical intermediate steps.

Prompt:

A farmer faces problems such as water wastage, irregular irrigation, and difficulty monitoring soil moisture.

Analyze the problem systematically:

Identify the major causes of water wastage.

Explain how soil moisture sensors monitor soil conditions.

Describe how a microcontroller controls the water pump.

Explain how automatic irrigation works.

Suggest methods to reduce water consumption.

Provide a final solution to improve irrigation efficiency.

OUTPUT:

Major Causes: Traditional irrigation methods, overwatering, and lack of soil moisture monitoring cause water wastage.

Soil Monitoring: Install soil moisture sensors to measure the water content in the soil.

Controller Operation: Use an Arduino or ESP32 microcontroller to receive sensor data and control the water pump.

Automatic Irrigation: When the soil becomes dry, the controller switches ON the pump. When sufficient moisture is reached, it switches OFF the pump.

Water Conservation: Supply water only when required and avoid unnecessary irrigation.

Final Solution: Implement an IoT-based smart irrigation system using sensors, microcontrollers, and automatic water pumps to improve water management and crop productivity.

4. Persona Pattern

Definition: Persona prompting instructs the AI model to respond from a specific professional role or identity.

Prompt:

Act as an experienced Agricultural Engineer specializing in smart farming and IoT technologies.

A farmer wants to develop an automatic irrigation system to reduce water wastage and improve crop productivity.

As an agricultural engineer, recommend suitable sensors, microcontrollers, water pumps, and IoT technologies. Explain how these components work together to automate irrigation.

OUTPUT:

As an Agricultural Engineer, I recommend implementing an IoT-based smart irrigation system using the following components:

Soil Moisture Sensor: Measures the moisture content in the soil.

Temperature Sensor: Monitors the surrounding temperature.

ESP32 Microcontroller: Receives sensor data and controls irrigation.

Water Pump: Supplies water to the agricultural field.

IoT Platform: Displays sensor readings and irrigation status.

The soil moisture sensor sends data to the ESP32 controller. When the moisture level becomes low, the controller activates the water pump. Once sufficient moisture is reached, the pump is switched OFF.

This system reduces water wastage, saves labour, and improves irrigation management.

5. Reverse Prompting

Definition: Reverse prompting is a technique in which the AI model asks questions to collect the necessary requirements before generating a suitable solution.

Prompt:

I want to develop an IoT-based smart irrigation system for agricultural fields.

Before suggesting a solution, ask me five important questions about:

Type of crop being cultivated.

Size of the agricultural field.

Soil moisture monitoring requirements.

Available budget and water supply.

Required sensors and microcontrollers.

After collecting my answers, generate a suitable smart irrigation system design.

OUTPUT:

The AI asks the following questions:

Which type of crop are you planning to cultivate?

What is the total size of your agricultural field?

How frequently do you want to monitor soil moisture?

What is your available budget for implementing the system?

Which water source will be used for irrigation?

Based on the answers, the AI can recommend suitable sensors, controllers, water pumps, and an irrigation system design.

6. Graph Prompting

Definition: Graph prompting represents information through connected nodes and relationships to explain the structure and workflow of a system.

Prompt:

Create a graph representation of an IoT-based smart irrigation system. Show the relationships between soil moisture sensors, temperature sensors, microcontrollers, IoT platforms, water pumps, and agricultural fields. Explain how information flows between these components.

OUTPUT:

          Soil Moisture Sensors
                   |
                   v
            Temperature Sensor
                   |
                   v
             ESP32 Controller
                   |
                   v
              IoT Platform
                   |
                   v
             Data Analysis
                   |
             +-----+-----+
             |           |
             v           v
        Low Moisture   Sufficient
             |         Moisture
             v           |
        Pump ON          v
             |         Pump OFF
             v
       Water Supply
             |
             v
       Agricultural Field
             |
             v
       Improved Irrigation

Explanation:

Soil moisture and temperature sensors collect information from the agricultural field. The data is sent to the ESP32 controller for processing.

The controller checks the soil moisture level. If the soil is dry, the water pump is switched ON. If sufficient moisture is available, the pump remains OFF.

This process helps automate irrigation and reduce unnecessary water usage.

7. Active Prompting

Definition: Active prompting is a technique in which the AI system identifies missing information and asks relevant questions to improve the accuracy of its response.

Prompt:

Help me design an IoT-based smart irrigation system.

First, identify the missing information required for the design. Ask relevant questions about crop type, soil conditions, field size, water availability, sensor requirements, and irrigation needs.

Use my answers to generate an improved irrigation plan. If any important information is missing, ask additional questions before finalizing the solution.

OUTPUT:

The AI identifies the following information requirements:

Type of crop and its water requirements.

Size and location of the agricultural field.

Soil type and moisture conditions.

Available water source and supply capacity.

Required sensors and microcontrollers.

Budget and power supply availability.

After collecting the required information, the AI generates a customized smart irrigation plan with suitable sensors, controllers, water pumps, and monitoring methods.

Step 3: Compare Different AI Tools

The generated prompts can be tested using the following AI tools:

ChatGPT

Google Gemini

Microsoft Copilot

Claude AI

Compare the generated responses based on reasoning, correctness, and token usage.

Step 4: Evaluation Using Rubrics

The responses are evaluated using the following criteria.

Evaluation Criteria

Marks

Reasoning

5

Correctness

5

Token Usage

5

Total

15

Evaluation Scale

5 - Excellent

4 - Very Good

3 - Good

2 - Average

1 - Poor

Evaluation Table

Prompt Pattern

Reasoning

Correctness

Token Usage

Zero-shot

4

5

5

Few-shot

5

5

4

Chain of Thought

5

5

3

Persona Pattern

4

5

4

Reverse Prompting

4

4

4

Graph Prompting

5

5

3

Active Prompting

5

4

3

Note: The scores are illustrative sample evaluations. Actual scores should be assigned after testing the prompts using the selected AI tools. Token usage scores are based on efficiency, where fewer tokens for a complete and correct response receive higher marks.

# Result: The various types of Prompts are executed successfully with generated the report.
