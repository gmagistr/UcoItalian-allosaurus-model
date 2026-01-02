# UcoItalian (Allosaurus fine-tuned model)

## Installazione
1) Trova la cartella pretrained di Allosaurus:
python -c "import allosaurus, os; print(os.path.join(os.path.dirname(allosaurus.__file__), 'pretrained'))"

2) Copia la cartella UcoItalian/ dentro quella pretrained/:
.../site-packages/allosaurus/pretrained/UcoItalian/

## Verifica
python -m allosaurus.bin.list_model

## Uso
allosaurus recognize -m UcoItalian audio.wav
