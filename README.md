import json
import random
from pathlib import Path

FILE = Path("flashcards.json")

def load_cards():
    if FILE.exists():
        try:
            return json.loads(FILE.read_text(encoding="utf-8"))
        except (json.JSONDecodeError, OSError):
            print("Could not read saved cards.")
    return []

def save_cards(cards):
    FILE.write_text(
        json.dumps(cards, ensure_ascii=False, indent=4),
        encoding="utf-8"
    )

def add_card(cards):
    question = input("Enter question: ").strip()
    answer = input("Enter answer: ").strip()

    if not question or not answer:
        print("Question and answer cannot be empty.")
        return

    cards.append({"question": question, "answer": answer})
    save_cards(cards)
    print("Flashcard added successfully!")

def view_cards(cards):
    if not cards:
        print("No flashcards available.")
        return

    for index, card in enumerate(cards, start=1):
        print(f"\n{index}. {card['question']}")
        print(f"   Answer: {card['answer']}")

def study_cards(cards):
    if not cards:
        print("Add some flashcards first!")
        return

    deck = cards.copy()
    random.shuffle(deck)

    print("\n--- Study Mode ---")

    for card in deck:
        print(f"\nQuestion: {card['question']}")
        input("Press Enter to reveal the answer...")
        print(f"Answer: {card['answer']}")
        choice = input("Continue? (y/n): ").lower().strip()

        if choice == "n":
            break

    print("\nStudy session finished!")

def delete_card(cards):
    view_cards(cards)

    if not cards:
        return

    try:
        number = int(input("\nEnter card number to delete: "))
        if 1 <= number <= len(cards):
            removed = cards.pop(number - 1)
            save_cards(cards)
            print(f"Deleted: {removed['question']}")
        else:
            print("Invalid card number.")
    except ValueError:
        print("Please enter a valid number.")

def main():
    cards = load_cards()

    while True:
        print("\n=== Python Flashcard App ===")
        print("1. Add flashcard")
        print("2. View flashcards")
        print("3. Study flashcards")
        print("4. Delete flashcard")
        print("5. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_card(cards)
        elif choice == "2":
            view_cards(cards)
        elif choice == "3":
            study_cards(cards)
        elif choice == "4":
            delete_card(cards)
        elif choice == "5":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
