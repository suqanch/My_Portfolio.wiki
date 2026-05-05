# Kamfu Automatic Meal Ordering Time Understanding System

## Project Overview

This project came from my internship in the AI Big Data Department at Guangdong Kamfu Technology. The module had one practical job: convert spoken meal-ordering requests into a date or time field the ordering system could use.

The hard part was not the calendar logic itself. Users often said short, incomplete, or dialectal expressions such as "今日下昼" and "听晚七点后". General-purpose extraction tools could recognize some time words, but the end-to-end accuracy was around 0.78, which was not stable enough for automatic ordering.

I built the final solution as a three-stage pipeline: recognize DATE / TIME spans, decide whether spans should be combined, and normalize the combined expression into a standard date.

![Kamfu time understanding pipeline](assets/kamfu-time-pipeline-en.svg)

## My Role

I was responsible for implementing and iterating the time understanding module:

- Prepared training and validation data from raw business expressions.
- Trained a custom spaCy NER model to recognize DATE and TIME spans.
- Designed a `combined` relation between entity pairs to decide whether fragments belong to one time constraint.
- Connected the merged expression to JioNLP for date normalization, then used validation errors to update data and rules.

## Task Definition

- Input: Chinese / Cantonese spoken ordering text after speech recognition.
- Output: standardized date or time constraint for the ordering system.
- Data scale: around 50 initial business examples and 300+ internal test cases.
- Intermediate labels: DATE, TIME, and the entity-pair relation `combined`.
- Target metric: end-to-end time understanding accuracy on the business test set.

This was not just an NER task. The system needed a complete orderable time, not a list of highlighted words. If "今日" and "下昼" are extracted separately but never merged, date normalization can still fail.

## Technical Approach

The pipeline runs as follows:

1. Receive one ordering sentence.
2. Extract DATE / TIME spans with a custom spaCy NER model.
3. Enumerate entity pairs and classify whether each pair has the `combined` relation.
4. Merge combinable spans into a complete time expression.
5. Use JioNLP to convert the expression into a standard date field.

For NER, I used controlled data augmentation. Date fragments, weekdays, relative dates, and time-period phrases were replaced within real ordering sentence patterns. This matched the data condition better than increasing model complexity: the dataset was small, but the business phrasing was concentrated.

For relation classification, I kept the label space deliberately small. The only relation type was `combined`. For example, "今日" and "下昼" should be merged, but not every DATE / TIME span in the sentence belongs to the same time constraint. Keeping the relation simple made annotation and error analysis easier.

JioNLP handled the final normalization step. That let the project reuse mature date-parsing rules while keeping the custom work focused on business-specific expression recognition and composition.

## Iteration Process

The first version used a general information extraction tool to recognize time expressions directly. It was quick to set up, but error analysis was messy. A wrong output could come from a missed span, a wrong boundary, an unmerged date/time pair, or a normalization mismatch.

After splitting the pipeline, each validation error became easier to act on:

- Missing DATE / TIME span: update the replacement dictionary or training examples.
- Correct spans but wrong merge: add or revise `combined` relation examples.
- Correct merged expression but wrong date: inspect the normalization input and rule behavior.

This structure mattered for delivery. Business feedback could be turned into targeted data or rule updates instead of a vague "model is wrong" issue.

## Results

Internal validation accuracy improved from 0.78 with the general solution to 0.96. The main gains came from:

- Custom NER coverage for high-frequency Cantonese, spoken, and relative time expressions in the ordering domain.
- Relation classification that reduced cases where entities were recognized but the final time expression was incomplete.

The project reinforced a practical lesson: in a small-data business setting, a clear and inspectable pipeline can be more useful than a larger end-to-end model. The important part is making every stage testable and repairable.

## References

- spaCy relation extraction article: [Implementing a custom trainable component for relation extraction](https://explosion.ai/blog/relation-extraction)
- spaCy relation extraction example code: [explosion/projects - rel_component](https://github.com/explosion/projects/tree/v3/tutorials/rel_component)
- JioNLP Chinese time parsing toolkit: [dongrixinyu/JioNLP](https://github.com/dongrixinyu/JioNLP)
