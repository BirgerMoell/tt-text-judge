# TT Text Judge

Ett litet, granskningsbart **LLM-as-judge-system** som mäter svensk textkvalitet mot skrivreglerna i [TT-språket](https://tt-spraket.tt.se/category/skrivregler/).

Systemet ger:

- en lokalt beräknad poäng på 0–100;
- delpoäng för sex källhänvisade dimensioner;
- regel-id, ordagrant belägg, allvarlighetsgrad, säkerhet och rättningsförslag för varje problem;
- en varsamt reviderad version av texten;
- valfri ensemble med 2–5 oberoende bedömningar och redovisad spridning;
- kalibreringsmått mot mänskligt poängsatta texter.

Det här är ett mått på **TT-stil och språklig kvalitet**, inte faktakontroll. TT-reglerna är skrivna för redaktionella texter. Genrer som juridik, poesi, teknisk dokumentation och sociala medier kan behöva egna vikter eller tillämpningsvillkor.

## Varför systemet är uppbyggt så här

Modellen får inte själv bestämma totalpoängen. Den bedömer varje dimension på en förankrad skala 0–4, och programmet räknar sedan ut totalpoängen med versionsstyrda vikter:

| Dimension | Vikt |
|---|---:|
| Allmän stil och tydlighet | 28 % |
| Förkortningar | 12 % |
| Sammanskrivning och särskrivning | 13 % |
| Böjning och genitiv | 12 % |
| Siffror, datum och tid | 18 % |
| Skiljetecken | 17 % |

Regexkontroller hittar kandidater som `25%`, `1.000`, `18:30` och `mellan 9–17`. De är bara granskningsledtrådar för modellen och ger aldrig automatiska poängavdrag. Det minskar falska träffar i exempelvis tabeller, citat och tekniska identifierare.

Varje rapporterat problem måste innehålla ett exakt textbelägg. Programmet tar bort problem vars belägg inte finns ordagrant i indatan. Med flera körningar redovisas både standardavvikelsen i totalpoäng och hur många körningar som stödde varje problem.

## Installation

Python 3.9 eller senare räcker; paketet har inga tredjepartsberoenden.

```bash
cd /Users/birgermoell/AI-Sweden/tt-text-judge
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -e .
export OPENAI_API_KEY="..."
```

Nyckeln läses bara från miljövariabeln och skrivs inte till filer. API-anrop använder `store: false`.

## Användning

Bedöm en fil och få en Markdownrapport:

```bash
tt-judge score artikel.txt
```

Bedöm standard input med tre oberoende körningar:

```bash
printf '%s' 'Andelen ökade med 25%.' | tt-judge score --runs 3
```

Få maskinläsbar JSON:

```bash
tt-judge score artikel.txt --runs 3 --json -o bedomning.json
```

Bedöm en kort sträng:

```bash
tt-judge score --text 'Mötet börjar 18:30 och ca. 25% deltar.'
```

Standardmodellen är `gpt-5.6-luna`, som stöder Responses API och Structured Outputs. Byt modell med `--model` eller `TT_JUDGE_MODEL`. En annan kompatibel Responses-endpoint kan anges med `--endpoint` eller `TT_JUDGE_ENDPOINT`.

## Kalibrera mot människor

Skapa en JSONL-fil där varje rad har `id`, `text` och `human_score` mellan 0 och 100. Ett litet formatexempel finns i `examples/calibration.example.jsonl`.

```bash
tt-judge calibrate examples/calibration.example.jsonl --runs 3 -o calibration.json
```

Rapporten innehåller:

- MAE (genomsnittligt absolutfel),
- RMSE,
- genomsnittlig bias, alltså modellpoäng minus människopoäng,
- Pearsons korrelation,
- poäng och absolutfel per text.

Ett produktionssystem bör kalibreras på minst 100 representativa texter, helst med två oberoende mänskliga bedömare. Lås modellversion och rubrikversion under jämförelser. Rapportera också människa–människa-överensstämmelse; modellen kan inte rimligen förväntas vara stabilare än själva bedömningsuppgiften.

## Källor och rubricering

Den maskinläsbara rubriken finns i [`src/tt_text_judge/data/rules.json`](src/tt_text_judge/data/rules.json). Den innehåller korta sammanfattningar, tillämpningsvillkor, exempel och källa för varje dimension.

Primärkällor:

- [Allmänna skrivregler](https://tt-spraket.tt.se/allmanna-skrivregler/)
- [Förkortningar](https://tt-spraket.tt.se/forkortningar/)
- [Sammanskrivning och särskrivning](https://tt-spraket.tt.se/sammanskrivning-och-sarskrivning/)
- [Knepiga böjningar](https://tt-spraket.tt.se/bojningar/)
- [Siffror](https://tt-spraket.tt.se/siffror/)
- [Skiljetecken](https://tt-spraket.tt.se/skiljetecken/)

TT-språket anger att materialet får användas fritt med källangivelse. Rubriken i projektet är sammanfattad och versionsmärkt med hämtningsdatum; kontrollera källorna och uppdatera versionen när TT ändrar sina råd.

API-integrationen använder OpenAI Responses API med ett strikt JSON-schema. Se [OpenAI API: Create a model response](https://developers.openai.com/api/reference/cli/resources/responses/methods/create) och [GPT-5.6 Luna](https://developers.openai.com/api/docs/models/gpt-5.6-luna).

## Test

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

Testerna kräver ingen API-nyckel och använder en falsk modellprovider. Ett fullständigt live-test kräver `OPENAI_API_KEY` och kostar API-användning.

## Viktiga begränsningar

- Poängen är ett instrumentmått, inte objektiv sanning.
- En LLM-domare kan ha genre-, ämnes- och dialektbias.
- Ensemblen mäter variation mellan körningar, inte hela osäkerheten.
- Korta texter kan ge mindre stabila delpoäng eftersom få regler är observerbara.
- Rättningsförslaget måste granskas av en människa innan publicering.
- Faktapåståenden, källskydd, juridiska risker och pressetik ligger utanför rubriken.

