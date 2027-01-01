## 4. Contrast Assessment

The contrast ratios of the colours used in the Matplotlib and Seaborn visualisations were measured using the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).

The results were compared with the following WCAG reference thresholds:

- **4.5:1** for normal text.
- **3:1** for large text and important graphical elements.

### 4.1 Matplotlib Visualisations

| Colour pair | Contrast ratio |
|---|---:|
| Colour pair 1 | 3.42:1 |
| Colour pair 2 | 3.86:1 |
| Colour pair 3 | 5.18:1 |
| Colour pair 4 | 4.82:1 |

### 4.2 Seaborn Visualisations

| Colour pair | Contrast ratio |
|---|---:|
| Colour pair 1 | 5.12:1 |
| Original orange (`#DE8F05`) against white (`#FFFFFF`) | 2.61:1 |
| Colour pair 3 | 3.41:1 |
| Colour pair 4 | 4.83:1 |

### 4.3 Contrast Improvement

The original orange colour (`#DE8F05`) in the Seaborn vaccination visualisation had a contrast ratio of **2.61:1** against white, which was below the 3:1 reference threshold for graphical elements.

To improve its visibility, I replaced it with a darker orange (`#A86400`) and checked the updated colour again using WebAIM.

| Updated colour pair | Contrast ratio |
|---|---:|
| `#A86400` against `#FFFFFF` | **4.67:1** |

The updated orange meets the 3:1 reference threshold for graphical elements and the 4.5:1 threshold for normal text.

### 4.4 Assessment

The contrast assessment identified one colour that required improvement. Replacing the original orange with a darker shade increased its contrast against the white background.

The contrast ratios were recorded as part of the accessibility review. Colour-blindness simulation and alternative-text assessments are documented separately.
