# AI Usage Documentation

## 1. AI Tools Used

We used OpenAI’s ChatGPT and Anthropic’s Claude as AI assistants throughout this project.

## 2. Tasks Delegated to AI

We used AI to help us with the following tasks:

For Question 1:

1. Exploring different ways to model neuronal firing patterns.
2. Writing, reviewing, and debugging Python code.
3. Choosing suitable statistical measures and plots.
4. Designing validation tests and finding possible edge cases.

For Question 2:

5. Explaining pandas and Matplotlib code line by line, so that we could understand and explain every cell.
6. Suggesting analysis steps and validation checks for the data audit, the cleaning steps and the outlier analysis.
7. Drafting the Markdown explanations, which we reviewed and changed when they included claims we could not support with the data.

We discussed the AI suggestions, checked whether they were useful, and decided which ones to use or change.

## 3. Examples of Important AI-Generated Code or Suggestions

Here are some examples of how AI helped us:

For Question 1:

1. Suggesting different ways to generate regular, irregular, and bursting spike patterns.
2. Suggesting a resampling method to prevent invalid inter-spike intervals.
3. Helping us create raster plots and ISI histograms using Matplotlib.
4. Suggesting the coefficient of variation (CV) as an additional measure for comparing firing patterns.
5. Suggesting a way to generate multiple realizations to check how stable the statistical measures were.

For Question 2:

6. The mapping dictionary for the operating-system categories and the checks that every original name was mapped (no empty values, crosstab of old vs new names, counts before and after merging).
7. The `get_storage_type` function that extracts the storage type from the `Memory` column.
8. The IQR rule for defining outliers and the comparison of the mean, median and correlations with and without them.
9. Comparing storage types only among laptops with the same amount of RAM (8 GB), to check whether the price differences between storage types were related to RAM.

## 4. Verification of Results

We checked our results in several ways:

For Question 1:

1. Comparing the simulated firing patterns with the expected characteristics of each neuron model.
2. Checking the mathematical definitions, calculations, and units of the statistical measures.
3. Comparing numerical results with the corresponding visualizations.
4. Testing different parameter values and recording durations to see how the models behaved.
5. Verifying that using the same random seed produces identical simulation results.
6. Running the entire notebook to find errors and check consistency between different sections.

For Question 2:

7. Testing the `get_storage_type` function on difficult examples before applying it, and checking all 39 distinct values of the `Memory` column next to their result by eye.
8. Checking that every number written in the Markdown cells appears in the output of a code cell.
9. Redrawing the price histogram with different bin widths (100 € and 500 €) to check that its shape did not depend on our choice of 200 €.

These checks helped us see whether the code matched our models and whether the results supported our conclusions.

## 5. Critical Evaluation of AI Suggestions

**Question 1: Handling invalid inter-spike intervals**

While developing the irregular neuron model, ChatGPT suggested setting a minimum value for non-positive inter-spike intervals. We questioned this suggestion because it could artificially increase the number of intervals at the minimum value and distort the ISI distribution. We asked ChatGPT for another option and decided to resample invalid intervals until we got a positive value.

**Question 1: Handling different recording durations**

While testing edge cases, we found two problems in the original code written by ChatGPT. The regular neuron model did not support non-integer recording durations, and the irregular neuron model generated a spike even when the recording duration was zero. We worked on fixing the AI-generated code and checked that the changes did not affect the original five-second simulation results.

**Question 2: claims we could not support**

When checking the ranges of the numerical columns, Claude first suggested writing that the values were "plausible for laptops". We did not have the knowledge to support this claim, so we replaced it with a check we could explain from the data: we looked at the rows with extreme values and checked that their other specifications were consistent with them (for example, the most expensive laptop has 32 GB RAM, while the median is 8 GB).

Claude also suggested adding a row to our audit summary stating that three text columns (`ScreenResolution`, `CPU_Type`, `GPU_Type`) have many different values (40, 93 and 106). We asked why this should be written at all, and why having many different values is a problem. Claude agreed that it is not a problem in the data and that the row could not be justified, and we removed it.

**Question 2: checking the numbers in the text**

Claude suggested writing that the merged Windows category contains "1048 + 8 + 45" laptops. This sum did not appear in any output, so we added a code cell that counts the Windows and macOS laptops before and after merging, and wrote only the numbers that this cell prints.

**Question 2: code that did not run**

Claude suggested computing the Spearman correlation with `method="spearman"`, which failed because this option needs the `scipy` library, which was not installed. Instead of adding another dependency, we computed Spearman as the Pearson correlation of the ranks, which is its definition.

**Question 2: a claim that depended on our choices**

Our first interpretation of the price histogram named the highest bin (400–600 €). After redrawing the histogram with bins of 100 € and 500 €, we saw that the position of the highest bin changes with the bin width, so we removed this claim and kept only the overall right-skewed shape, which did not change.
