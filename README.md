Репозиторий с учебными и практическими проектами по Computer Vision и NLP. 

## Содержание

### Computer Vision
*   **ResNet20 (CIFAR-10):** Сверточная сеть с Skip-connections и BatchNorm. Использованы аугментации RandomCrop и RandomErasing.
*   **AlexNet (Mini-Imagenet):** Реализация классической архитектуры для классификации 100 классов.
*   **LeNet-5 (MNIST):** Базовая имплементация первой сверточной сети.

### NLP
*   **Fine-tuning RuBERT (Kinopoisk):** Дообучение `rubert-base-cased` через Trainer API на данных Кинопоиска.
*   **RNN + Attention:** Классификация текста с кастомным слоем внимания. Реализовано извлечение ключевых слов на основе весов Attention.
*   **Seq2Seq Chatbot (PersonaChat):** Encoder-Decoder на LSTM-ячейках. Использован механизм Teacher Forcing.

## Стек
*   **Core:** PyTorch, Torchvision, TorchText.
*   **NLP:** Hugging Face (Transformers, Datasets, Evaluate), Spacy.
*   **Data/ML:** Scikit-learn, Pandas, NumPy, Librosa.
