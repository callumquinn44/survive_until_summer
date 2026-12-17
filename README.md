# Survive Until Summer

Demo Video:

https://github.com/user-attachments/assets/de495cf6-bef4-4adb-8ecf-b87e093968ff

## Description
A university student budgeting game where you try to make it through the school year without going broke. You start with a bank balance and are given a monthly allowance, and have to budget your money around rent, food, and random inconveniences. Every month you choose how much money to spend on "fun" so you don't burn out and succumb to the stresses and anxieties of university.

The game will give you a suggestion each month on how much fun money you can spend to have at least a 90% chance of not going broke. The suggestion is determined using binary search.

## Features
- Sliders for the starting bank balance, monthly allowance, rent, food and fun money
- Chart showing your money over time
- Play month button
- New game button
- Balance that updates after every month
- Happiness value that updates every month based on your fun budget
- Table showing the random inconveniences you face each month
- The suggestion uses binary search and 500 simulations each guess

## Steps to Run
1. In google colab run the line pip install --upgrade gradio in its own cell
2. Copy and paste my code into the next cell and run it

## Lessons Learned
I got a lot better at using Gradio and got a lot more comfortable with sliders, buttons and tables. I also learned the different ways that you can implement a binary search into your code, I was able to use it to simulate the fun budget and give suggestions.

## Opportunities
I could add a way to make money monthly aside from a monthly allowance such as a job as a tutor. I could also make the user have to make decisions when the random inconveniences pop up to make it more engaging. I could also add different difficulty levels that increase or decrease how often surprise expenses come up and how costly they are.

## Wins
I am proud that I was able to create a simulation that tells you how much fun money you should spend and updates each month. I also like that I was able to create my own random expenses including breaking your phone and having to get it fixed which actually happened to me recently.

