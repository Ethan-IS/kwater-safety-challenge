# K-water Safety Challenge

**From a workplace photo to an evidence-backed hazard report.**

![An industrial pump hall with a hose crossing a marked pedestrian aisle, highlighted by four amber corner marks](docs/assets/hose-crossing.png)

<sub>AI-generated illustration of a hose crossing a marked walkway.</sub>

A hose across a marked walkway gives the model a concrete relationship to check. It looks for where a hazard sits and whether it intersects a work or walking route. The report records the hazard type, visible evidence, a preventive measure, a risk rating, and a relevant regulatory reference.

Built by **InnoSquad** as a solo entry to the **5th K-water AI Challenge** in 2026. [K-water challenge announcement](https://www.kwater.or.kr/kiwe/news/notiView.do?brdId=KW17&s_mid=2034&seq=141216)

[Experiment log (Korean)](docs/work-log.md) · [Submission ledger](runs/submissions.tsv)

## How it works

```mermaid
flowchart LR
    photo(["Workplace photo"]) --> base["Scene scan<br/>Qwen3-VL-4B + LoRA"]
    photo --> screen["Hazard candidates<br/>Image and region features"]
    base --> verify["Photo review<br/>Location and access"]
    screen --> verify
    verify --> result(["Structured JSONL report"])
    law["Regulatory references"] --> result

    classDef endpoint fill:#dcecf7,stroke:#527b98,color:#102c3b
    classDef review fill:#fde9c5,stroke:#a76519,color:#34220d
    class photo,result endpoint
    class verify review
```

1. **Scan the scene.** Qwen3-VL-4B with LoRA proposes hazards from the full photo.
2. **Review the evidence.** Hazard-specific classifiers surface candidates the first pass may miss. A closer view checks relationships such as a hose crossing a walking surface or an accessible moving part.
3. **Write the report.** The pipeline assembles the evidence and recommendations into the competition's JSONL format. The submission ZIP bundles the model and inference dependencies for offline scoring.

## Results

| First Public score | Best Public score | Last candidate |
| :---: | :---: | :---: |
| 45.76 | **47.69** | 43.95 |

The December 7 submission earned the best score. InnoSquad ranked **416th of 625 teams** at the leaderboard snapshot on December 11, 2026, at 00:11 KST. [Official leaderboard](https://hackathon.imaginationgroup.co.kr/kwater/#leaderboard)

### Local verification

| Check | Observed result |
| --- | --- |
| Data and output integrity | Matched **1,045** training photos to their labels. **10/10** sample outputs passed the official format check on Apple Silicon. |
| Paired hazard classification | On the same **44 photos**, hazard-type macro F1 rose from **0.5943 to 0.8103** after adding and reviewing candidates for falls, hazardous exposure, and walking-surface hazards. |
| Grouped validation | Grouped similar photos before splitting **645** training photos and **200** validation photos for the new classifiers. The fixed validation photos were reused for threshold tuning and error review. |
| Packaged inference | Ran both ZIPs on the same **seven targeted photos** with Mac MPS. Slip and trip true positives increased from **5 to 6** with zero false positives in both runs. Both passed the official format check on all seven outputs. |

Some photos in the early diagnostic runs overlapped with earlier training data. The final 9.92 GB candidate received the same score on both duplicate submissions, **3.74 points** below the team's best Public score.

## About this repository

This case study archives the model design, validation results, and six scored submissions. The original photos, model weights, and submission ZIPs are stored with the local experiment workspace.
