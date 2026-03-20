## Requirements

Make sure you have Python 3.8 or higher installed.

### Install the necessary libraries

Install all required libraries:
   pip install -r requirements.txt

## How to Run

### Train the AI Agent
To start training the agent:
   python agent.py

The training will automatically save the model in the `model/` folder.

### Test the Trained AI Agent
Once the model is trained:
   python test.py

The AI will play 3 games using the saved model and show the score.

### Play Snake Manually
If you want to play Snake yourself:
   python snake_game_human.py

Use arrow keys to control the snake.


**Project Structure**
agent.py                → Training logic
game.py                 → Snake game logic (AI)
model.py                → Neural network and trainer
model/
  model.pth           → Saved model after training
test.py                 → Test the trained AI
snake_game_human.py     → Play Snake as a human
requirements.txt        → Required libraries
README.txt              → This guide


---

*Note:* Training can take several minutes. The agent starts making random moves but improves over time.