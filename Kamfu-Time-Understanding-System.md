# Kamfu Automatic Meal Ordering Time Understanding System

## Project Overview

This project was part of my internship at the AI Big Data Department of Guangdong Kamfu Technology. The project addressed time understanding in an automatic meal ordering system. User-spoken time expressions are not always written in standard Mandarin, especially in Cantonese and dialectal scenarios where relative dates, spoken time periods, and incomplete expressions are common.

My work was to recognize these expressions and convert them into standardized dates that the system could use. The final solution did not rely on a large end-to-end model. Instead, I decomposed the problem into three steps: extract time-related entities, determine whether entities should be combined, and normalize the resulting expression into a date.

![Kamfu time understanding pipeline](assets/kamfu-time-pipeline-en.svg)

## Background and Motivation

Time expressions in meal ordering conversations are often not complete sentences. A user may say phrases such as "今日下昼" or "听晚七点后", or place the date and time in different parts of the sentence. General NER tools can recognize some entities, but their stability on this business data was not enough. The initial accuracy was around 0.78, which did not meet the requirement for automatic ordering.

The core problem was not simply recognizing entities such as "today" or "afternoon". The system also had to decide whether several fragments formed one complete time expression. For example, "今日" and "下昼" should be treated as a single normalizable time constraint, not as two isolated entities.

## My Work

I was mainly responsible for implementing and iterating the time understanding module, including training data preparation, entity recognition, relation classification, date normalization, test set construction, and validation issue analysis. The business side provided original ordering expressions and test feedback. I used error cases to add samples, adjust rules, and revalidate model outputs.

## Data and Task Definition

- Input: Chinese / Cantonese spoken text after speech recognition.
- Output: standardized date or time constraints usable by the ordering system.
- Data scale: around 50 initial business examples and 300+ internal test cases.
- Intermediate labels: DATE and TIME entities, plus whether an entity pair has a `combined` relation.
- Evaluation target: end-to-end time understanding accuracy on the business test set.

This was not a pure NER task. The system needed an orderable time, not just a list of highlighted words. I therefore split the task into two levels. The first level recognized candidate time fragments, and the second level decided whether these fragments should be merged. Only the merged expression was passed into date normalization.

This decomposition also made annotation clearer. DATE and TIME described entity types, while `combined` described whether two entities belonged to the same time constraint. For example, "今日" and "下昼" could be identified as separate entities, but relation classification was still needed to merge them into "今日下昼".

## System Architecture

The overall pipeline was:

1. Sentence input.
2. A custom spaCy NER model extracts DATE / TIME spans.
3. Entity pairs are enumerated. BERT representations are concatenated and passed into a logistic regression classifier to determine whether the `combined` relation exists.
4. Combinable entities are merged into a complete time expression.
5. JioNLP is used to normalize the expression into a standard date.

The benefit of this design is that each step can be inspected independently. If entity recognition fails, the issue can be traced back to annotation or augmented data. If relation classification fails, entity combinations can be analyzed. If normalization fails, the issue is usually in the connection between the expression and date rules. Compared with directly outputting the final date, this decomposition makes errors easier to locate and the system easier to maintain.

## Method Design

For entity recognition, I trained a custom spaCy NER model. Training data was augmented by replacing date and time entities. The project maintained replacement dictionaries for date fragments, weekdays, relative time expressions, and time periods, expanding the training set while preserving the original sentence patterns. This method was simple but suitable for the business setting: the original dataset was small, and the expressions were concentrated in meal ordering scenarios, so controlled augmentation was more useful than simply increasing model complexity.

For relation classification, I pooled entity vectors, concatenated entity-pair representations, and classified whether the pair should be combined. The process first obtained contextual entity representations, then enumerated entity pairs in a sentence and classified whether each pair had the `combined` relation. Since the project only needed one bidirectional relation type, there was no need to model complex directional relations. With n entities, pair enumeration has O(n^2) complexity, which was acceptable because ordering sentences are usually short.

For date normalization, I used JioNLP to convert the extracted and merged natural language time expression into a standard date field. This reused a mature tool for date rules and allowed the project to focus on business expression recognition and combination.

## Development Process

The early version tried to use a general information extraction tool to directly recognize time expressions. This was quick to set up, but errors were hard to fix. Sometimes entities were missed; sometimes entities were recognized but not combined; sometimes "afternoon" was detected but not linked to the preceding date. When all these issues were mixed into one final output, it was difficult to decide whether to add rules, add data, or change the model.

I then decomposed the process. The first step trained entity recognition separately, focusing on DATE / TIME recall and span boundaries. The second step trained relation classification specifically for whether two entities should be combined. The third step passed the merged expression into JioNLP. With this structure, each error could be traced to a specific stage.

For entity recognition, most iteration came from recycling error cases. If an expression in the test set was not recognized, it was added back to the replacement dictionary or training data, and the model was retrained. In a small-data business scenario, the quality of error cases mattered more than raw data size, because many failures came from recurring expression variants.

For relation classification, the key was to avoid simply joining all adjacent time words. Dates and time periods often need to be merged, but not every DATE / TIME span in a sentence belongs to the same time constraint. By explicitly modeling the `combined` relation, the system separated entity recognition from entity composition and reduced hard-coded rules.

## Experiments and Results

Internal validation showed that time understanding accuracy improved from 0.78 with the general solution to 0.96. The improvement came mainly from two sources. First, custom entity recognition covered high-frequency expressions in the ordering scenario. Second, relation classification combined fragmented time spans into complete constraints, reducing cases where entities were recognized but the final time was still wrong.

Beyond accuracy, another practical benefit was interpretability. When a general tool produced a wrong result, only the final error was visible. With the decomposed pipeline, entity outputs, relation outputs, and normalization outputs could all be inspected, making it easier to locate the problem.

## Challenges and Tradeoffs

The main challenge was the long tail of dialectal and spoken expressions. Rules can cover frequent patterns quickly, but maintenance cost rises as expression types increase. General models, on the other hand, are not stable enough for this business setting. The final choice of "small models + clear pipeline + date normalization tool" was a balance among delivery time, interpretability, and stability.

Another tradeoff was keeping relation types minimal. The project only defined the `combined` relation and did not introduce containment, temporal order, dependency, or other complex relations. This kept training and error analysis more direct.

This project taught me that an NLP module in a business system does not always need the most complex model. It is often more important to define task boundaries clearly, so that each step can be tested, corrected, and explained. In small-data scenarios, a maintainable pipeline is often more reliable than a single end-to-end output.

## References

- spaCy relation extraction article: [Implementing a custom trainable component for relation extraction](https://explosion.ai/blog/relation-extraction)
- spaCy relation extraction example code: [explosion/projects - rel_component](https://github.com/explosion/projects/tree/v3/tutorials/rel_component)
- JioNLP Chinese time parsing toolkit: [dongrixinyu/JioNLP](https://github.com/dongrixinyu/JioNLP)
