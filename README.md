<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0f2027,50:203a43,100:2c5364&text=Nouhayla%20Ennadri&fontColor=ffffff&fontSize=48&fontAlignY=38&desc=PhD%20Student%20%C2%B7%20AI%20for%20Healthcare&descAlignY=58&descSize=18" alt="Nouhayla Ennadri" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2EC4B6&center=true&vCenter=true&width=640&lines=Learning+from+medical+data+without+many+labels;Combining+images%2C+records%2C+labs+%26+signals;Training+across+hospitals%2C+keeping+data+private;Towards+earlier+diagnosis+%26+personalized+care" alt="Research summary" />
</p>

---

## About me

I'm a **PhD student in Artificial Intelligence** at **Université Euromed de Fès (UEMF)**, Morocco.

Hospitals have a lot of data but few expert labels, the data comes in many forms, and it can't leave the hospital. My research tries to build AI that works **with all three constraints at once**.

> **Thesis:** *Federated Self-Supervised Multimodal Foundation Models for Label-Efficient Early Detection and Risk Stratification in Personalized Healthcare*

## Research at a glance

```mermaid
flowchart LR
    A["Imaging"] --> M
    B["Clinical records"] --> M
    C["Lab results"] --> M
    D["Physiological signals"] --> M
    M(["Multimodal foundation model<br/><i>self-supervised · few labels</i>"])
    H1["Hospital A"] <-. "federated: model updates only,<br/>patient data stays local" .-> M
    H2["Hospital B"] <-.-> M
    M --> E["Early detection"]
    M --> R["Risk stratification"]
```

| Area | In one line |
|---|---|
| **Self-supervised learning** | Learn useful features from unlabelled data |
| **Multimodal learning** | Fuse images, text, labs and signals into one representation |
| **Federated learning** | Train across institutions without sharing patient data |
| **Clinical impact** | Detect disease earlier and personalize risk |

## Currently

- Mapping the state of the art in self-supervised, multimodal and federated healthcare AI
- Reading: **SimCLR** → **ConVIRT** → **FedAvg**
- Building my first federated + self-supervised baseline

## Publications

<sub>Coming soon. This section will grow during the PhD.</sub>

## Get in touch

[nouhaylaennadri.vercel.app](https://nouhaylaennadri.vercel.app)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:2c5364,50:203a43,100:0f2027&section=footer" />
</p>
