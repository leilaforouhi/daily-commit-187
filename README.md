def find_longest_sentence(sentenceS):
    return max(sentences, key=len)


if __name__ == "__main__":
    sentences = [
        "Python is useful",
        "Daily commits improve programming skills",
        "GitHub tracks developer progress"
    ]

    print("Sentences:")
    for sentence in sentences:
        print(sentence)

    print(f"\nLongest sentence: {find_longest_sentence(sentences)}")
