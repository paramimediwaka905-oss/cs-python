def display_welcome_message() -> None:
    """Display the welcome banner and instructions."""
    print("=" * 45)
    print("        WELCOME TO THE PYTHON QUIZ GAME")
    print("=" * 45)
    print("Answer each question to earn points. Good luck!\n")


def get_player_name() -> str:
    """Prompt the user for a non-empty name."""
    while True:
        player_name = input("Enter your name: ").strip()
        if player_name:
            return player_name
        print("Name cannot be empty. Please try again.")


def ask_question(question_number: int, prompt: str, correct_answers: tuple[str, ...]) -> bool:
    """Ask a single question and evaluate the answer case-insensitively."""
    while True:
        user_answer = input(f"Q{question_number}. {prompt} ").strip().lower()
        if user_answer:
            break
        print("Please enter an answer before continuing.")

    if user_answer in correct_answers:
        print("Correct!\n")
        return True

    print(f"Not quite. Expected answer: {correct_answers[0].title()}\n")
    return False


def get_score_message(score: int, total_questions: int) -> str:
    """Return a feedback message based on the user's final score."""
    if score == total_questions:
        return "Outstanding! You got every question right."
    if score >= 2:
        return "Great job! You have a solid grasp of the basics."
    if score == 1:
        return "Nice effort! Keep practicing to boost your score."
    return "Don't worry—review the concepts and try again!"


def run_quiz() -> None:
    display_welcome_message()
    player_name = get_player_name()
    print(f"\nHi {player_name}, let's begin!\n")

    questions = [
        (
            "Which keyword is used to define a function in Python? (def / func)",
            ("def",),
        ),
        (
            "What data type stores True or False values? (boolean / bool)",
            ("boolean", "bool"),
        ),
        (
            "Which cloud platform hosts Git repositories for collaboration? (github / git hub)",
            ("github", "git hub"),
        ),
    ]

    score = 0
    total_questions = len(questions)

    for index, (prompt, valid_answers) in enumerate(questions, start=1):
        if ask_question(index, prompt, valid_answers):
            score += 1

    print("=" * 45)
    print(f"Final Score for {player_name}: {score}/{total_questions}")
    print(get_score_message(score, total_questions))
    print("=" * 45)


if __name__ == "__main__":
    run_quiz()

