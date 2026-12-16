# 0/1 Knapsack


### Questions

<details>
<summary>Identification of this Pattern</summary>
- Pattern covers problems where you include/exclude an item to find an optimal solution (min/max)
- Unbounded knapsack - supply of items is unlimited
- Fractional Knapsack is Greedy - _**Link to that**_

</details>

<details>
<summary>[0/1 Knapsack Problem](https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1) - Given list of items with their values and weights and a bag with weight W, choose items to fill in the bag such that profit is maximised.</summary>
- We need **BASE CONDITION + CHOICE DIAGRAM**

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VRBHCJDT%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T183918Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAFBQ7rQrgzdg7AxdAqFS6UC7xvfodRHfjb1B%2FcmR%2FhyAiEA9VPYJUXBw5NXTlLEWlh70u8f6JjBmveQj9rFEm%2B9jCcqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDI1do0WJe1cbN3XStSrcA17l%2FYLeI9b5lre8nHGCFHRu2P7eFjOEOqh2FZxPdR7DLHBeuKS3DU3lnw%2BrAzBcaTz5WY2UJQEtj0rNvIb048SFtxBvv9dIYtcBmKeELxGUZb3OXt2hLPV%2B7iwqLztZe5ibrZ5AzWC%2BXurz2MTOJ7mneQ8URBSiJ1LUKsmRjWdoyOV4OLi9TBaaaYx47wj%2FQddyiyPhA%2BRiFWzocB9u5WqJjGdsu7H26PKmaz6AOClKAvgJfkPhwzFg9qiZZ%2B17WkkYp5nDzKTzaQxFc0f9Sa%2BkzpFAGLKxJ%2F%2Bndq4%2BzgW1skrLYgq7uBZGJ3nGxX8CGfLXI0ZqNtcm%2FuZSxcaW8dL%2FG8NZo5ZrTwf9tS6Fn8axyBKRSSyOV9ve%2FT9Qk81mLjTryjQKBg0dLZMPEtucQpg9emJ2FhCDZjpOFZaZI%2FBoAvR65lOQBoZBsRAacASaVgi34%2BR8hIAqwDkiLvNPcx98SrkAQ0KVHJI6ZL4x5UkI8ZKPkNjme3cDMoYwMlggV2MBV8Kvd8dplO0LIQ49V6%2BAxPehqpql5PhD1De4Xz99%2FmSKe2%2B0IjIb1rlHBFh645Y6BD4DKl413riQIUd%2FYTvm7G3xYhfacFqt%2BwfFKCk5%2FDuATl66UYCteNljMOOLi9kGOqUB%2FYBBbTezDXdUXu3ncaiUxjBQg%2BhSXDlGgvS8CSqva4NII49LN1L1EEg8xvwuPAHJJxsiQg4Apag4tMwFMnlWxjUf23P%2FShVZSv1HxIbqsMC3GBMSAZp6tl%2BVMNb8ljpyb10IU6XtU0368IG%2F6Rxy0Cr%2FmATzPsm77%2Fzr6fHtGqcKp37iP5sJHY6YG0F5oJzDpgTv2MxOVDIfqHFFL55dwoaxUWg9&X-Amz-Signature=709b096abc6e5398218ac0495cd6ee7cdb87cb6389661f16919f6e7e58c002fa&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=da84f04814278463&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VRBHCJDT%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T183918Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAFBQ7rQrgzdg7AxdAqFS6UC7xvfodRHfjb1B%2FcmR%2FhyAiEA9VPYJUXBw5NXTlLEWlh70u8f6JjBmveQj9rFEm%2B9jCcqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDI1do0WJe1cbN3XStSrcA17l%2FYLeI9b5lre8nHGCFHRu2P7eFjOEOqh2FZxPdR7DLHBeuKS3DU3lnw%2BrAzBcaTz5WY2UJQEtj0rNvIb048SFtxBvv9dIYtcBmKeELxGUZb3OXt2hLPV%2B7iwqLztZe5ibrZ5AzWC%2BXurz2MTOJ7mneQ8URBSiJ1LUKsmRjWdoyOV4OLi9TBaaaYx47wj%2FQddyiyPhA%2BRiFWzocB9u5WqJjGdsu7H26PKmaz6AOClKAvgJfkPhwzFg9qiZZ%2B17WkkYp5nDzKTzaQxFc0f9Sa%2BkzpFAGLKxJ%2F%2Bndq4%2BzgW1skrLYgq7uBZGJ3nGxX8CGfLXI0ZqNtcm%2FuZSxcaW8dL%2FG8NZo5ZrTwf9tS6Fn8axyBKRSSyOV9ve%2FT9Qk81mLjTryjQKBg0dLZMPEtucQpg9emJ2FhCDZjpOFZaZI%2FBoAvR65lOQBoZBsRAacASaVgi34%2BR8hIAqwDkiLvNPcx98SrkAQ0KVHJI6ZL4x5UkI8ZKPkNjme3cDMoYwMlggV2MBV8Kvd8dplO0LIQ49V6%2BAxPehqpql5PhD1De4Xz99%2FmSKe2%2B0IjIb1rlHBFh645Y6BD4DKl413riQIUd%2FYTvm7G3xYhfacFqt%2BwfFKCk5%2FDuATl66UYCteNljMOOLi9kGOqUB%2FYBBbTezDXdUXu3ncaiUxjBQg%2BhSXDlGgvS8CSqva4NII49LN1L1EEg8xvwuPAHJJxsiQg4Apag4tMwFMnlWxjUf23P%2FShVZSv1HxIbqsMC3GBMSAZp6tl%2BVMNb8ljpyb10IU6XtU0368IG%2F6Rxy0Cr%2FmATzPsm77%2Fzr6fHtGqcKp37iP5sJHY6YG0F5oJzDpgTv2MxOVDIfqHFFL55dwoaxUWg9&X-Amz-Signature=68dab5e28eeb5854c8f774a8c4b970dbd5d50f740e2619d41ec8ffe49d54d39e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=69a96637354307a7&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VRBHCJDT%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T183918Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAFBQ7rQrgzdg7AxdAqFS6UC7xvfodRHfjb1B%2FcmR%2FhyAiEA9VPYJUXBw5NXTlLEWlh70u8f6JjBmveQj9rFEm%2B9jCcqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDI1do0WJe1cbN3XStSrcA17l%2FYLeI9b5lre8nHGCFHRu2P7eFjOEOqh2FZxPdR7DLHBeuKS3DU3lnw%2BrAzBcaTz5WY2UJQEtj0rNvIb048SFtxBvv9dIYtcBmKeELxGUZb3OXt2hLPV%2B7iwqLztZe5ibrZ5AzWC%2BXurz2MTOJ7mneQ8URBSiJ1LUKsmRjWdoyOV4OLi9TBaaaYx47wj%2FQddyiyPhA%2BRiFWzocB9u5WqJjGdsu7H26PKmaz6AOClKAvgJfkPhwzFg9qiZZ%2B17WkkYp5nDzKTzaQxFc0f9Sa%2BkzpFAGLKxJ%2F%2Bndq4%2BzgW1skrLYgq7uBZGJ3nGxX8CGfLXI0ZqNtcm%2FuZSxcaW8dL%2FG8NZo5ZrTwf9tS6Fn8axyBKRSSyOV9ve%2FT9Qk81mLjTryjQKBg0dLZMPEtucQpg9emJ2FhCDZjpOFZaZI%2FBoAvR65lOQBoZBsRAacASaVgi34%2BR8hIAqwDkiLvNPcx98SrkAQ0KVHJI6ZL4x5UkI8ZKPkNjme3cDMoYwMlggV2MBV8Kvd8dplO0LIQ49V6%2BAxPehqpql5PhD1De4Xz99%2FmSKe2%2B0IjIb1rlHBFh645Y6BD4DKl413riQIUd%2FYTvm7G3xYhfacFqt%2BwfFKCk5%2FDuATl66UYCteNljMOOLi9kGOqUB%2FYBBbTezDXdUXu3ncaiUxjBQg%2BhSXDlGgvS8CSqva4NII49LN1L1EEg8xvwuPAHJJxsiQg4Apag4tMwFMnlWxjUf23P%2FShVZSv1HxIbqsMC3GBMSAZp6tl%2BVMNb8ljpyb10IU6XtU0368IG%2F6Rxy0Cr%2FmATzPsm77%2Fzr6fHtGqcKp37iP5sJHY6YG0F5oJzDpgTv2MxOVDIfqHFFL55dwoaxUWg9&X-Amz-Signature=b9e717ee8588d77be69504ef6bd4d2f69704e778d10759a9e27ae42b97745f69&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9c90c862f6fb3eda&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RLMYT52P%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T183919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC7QCeV5%2F8G1AWJvAZpy1EBxPvp3erJdhXULt1Ed1QHZQIhAOb7FDhuIS2cicXhbWxBf%2BTtM%2BDr2zZsVD3vnIH6UzuHKogECKH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwumaV28pdp9P%2BLTMAq3AMUkNk1IrOFUBDE29l51qun5zAVX4u4UvL4AB1L%2BJS7faezU%2BrAMCLfr7XlTZjsLlozlzYtj3hhRANjLTaPrsRYOwpzNBGiX1F07UMpB1ueeauvuGTy8XaS%2FXzZilqYQOLg7AYLfzviV6RFqqHIlqW%2B%2FlPQVYqCGZfudmg3kTUXCCc%2BU2CCnE6v0%2Fl1VdnpYN7Ddl1QEvdL7u1oTSJn1mkqOE0jscdXEKxLLbXPf2HcUQrimvxn62IdnxaI4C%2BLFgLtqV%2BxPFr9clqjfPdAcPRqtlif7K7lK0mNBd8MbR38gO0AzNujjoQj8Xme7xeNiSH78q3899%2BIuJe5TPVjx3TivM%2BOHJZQzutW05m%2BIq2Qn%2Bl5g%2B4QSjzgGz%2BNueBTBh2Ht%2Ft2cAQQ5jDzi%2Fk5WCXEjWNA7LYOPvJZFeBiWgfUtC%2FdtLCjdztLLmAVceK07xEL9XKHVTQFMWLc8Mbv%2FDFVBSdDlzWgn%2F5uCrRhmzwYaivSwElZ6vxelnaNKEFSg7JiTYKKLuQ0pqdNV1JvOJkgKJHIFomZ4PYsItvJg7zaOCVBggwszQD1NX%2B5S4nQ%2BX0ypWE%2Futs2EStOBuTEddbU3QFGrFKlxxj%2B1S7gK2k4dhLb1Vwj%2BoW8I4DiDjDCiovZBjqkATEW8pJHgOgAjEom7NNys3zSFOZJDvCvomLj%2FqXJx%2BTm%2BtAcfKwQZ9cpsQc%2B4YyeygwXW2lLWhoWp%2FgQ4wNuGFFjdbu0hPn8Oc1gvn69Ml%2FBmgFJUD1al8Z8McbgmWAfyS1JixDxDLTALH16ouDvMpjldF6NlEd4M7SOq00Wc52pV18pDzd5WhvR0PTefub9A5%2FdhjkqyQHPpZtTiEUYyzwEEMD2&X-Amz-Signature=e91b895eb3f670d6f39be5f5e7585b1a093087aaa7792f7e02e691e3d502d136&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4d14103292bb6db5&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RLMYT52P%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T183919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC7QCeV5%2F8G1AWJvAZpy1EBxPvp3erJdhXULt1Ed1QHZQIhAOb7FDhuIS2cicXhbWxBf%2BTtM%2BDr2zZsVD3vnIH6UzuHKogECKH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwumaV28pdp9P%2BLTMAq3AMUkNk1IrOFUBDE29l51qun5zAVX4u4UvL4AB1L%2BJS7faezU%2BrAMCLfr7XlTZjsLlozlzYtj3hhRANjLTaPrsRYOwpzNBGiX1F07UMpB1ueeauvuGTy8XaS%2FXzZilqYQOLg7AYLfzviV6RFqqHIlqW%2B%2FlPQVYqCGZfudmg3kTUXCCc%2BU2CCnE6v0%2Fl1VdnpYN7Ddl1QEvdL7u1oTSJn1mkqOE0jscdXEKxLLbXPf2HcUQrimvxn62IdnxaI4C%2BLFgLtqV%2BxPFr9clqjfPdAcPRqtlif7K7lK0mNBd8MbR38gO0AzNujjoQj8Xme7xeNiSH78q3899%2BIuJe5TPVjx3TivM%2BOHJZQzutW05m%2BIq2Qn%2Bl5g%2B4QSjzgGz%2BNueBTBh2Ht%2Ft2cAQQ5jDzi%2Fk5WCXEjWNA7LYOPvJZFeBiWgfUtC%2FdtLCjdztLLmAVceK07xEL9XKHVTQFMWLc8Mbv%2FDFVBSdDlzWgn%2F5uCrRhmzwYaivSwElZ6vxelnaNKEFSg7JiTYKKLuQ0pqdNV1JvOJkgKJHIFomZ4PYsItvJg7zaOCVBggwszQD1NX%2B5S4nQ%2BX0ypWE%2Futs2EStOBuTEddbU3QFGrFKlxxj%2B1S7gK2k4dhLb1Vwj%2BoW8I4DiDjDCiovZBjqkATEW8pJHgOgAjEom7NNys3zSFOZJDvCvomLj%2FqXJx%2BTm%2BtAcfKwQZ9cpsQc%2B4YyeygwXW2lLWhoWp%2FgQ4wNuGFFjdbu0hPn8Oc1gvn69Ml%2FBmgFJUD1al8Z8McbgmWAfyS1JixDxDLTALH16ouDvMpjldF6NlEd4M7SOq00Wc52pV18pDzd5WhvR0PTefub9A5%2FdhjkqyQHPpZtTiEUYyzwEEMD2&X-Amz-Signature=3f539f8ef887ebcb893235788ba0d848fda83880c7a65981c1483fd12d766663&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0b3e85a5be7c1353&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RLMYT52P%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T183919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC7QCeV5%2F8G1AWJvAZpy1EBxPvp3erJdhXULt1Ed1QHZQIhAOb7FDhuIS2cicXhbWxBf%2BTtM%2BDr2zZsVD3vnIH6UzuHKogECKH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwumaV28pdp9P%2BLTMAq3AMUkNk1IrOFUBDE29l51qun5zAVX4u4UvL4AB1L%2BJS7faezU%2BrAMCLfr7XlTZjsLlozlzYtj3hhRANjLTaPrsRYOwpzNBGiX1F07UMpB1ueeauvuGTy8XaS%2FXzZilqYQOLg7AYLfzviV6RFqqHIlqW%2B%2FlPQVYqCGZfudmg3kTUXCCc%2BU2CCnE6v0%2Fl1VdnpYN7Ddl1QEvdL7u1oTSJn1mkqOE0jscdXEKxLLbXPf2HcUQrimvxn62IdnxaI4C%2BLFgLtqV%2BxPFr9clqjfPdAcPRqtlif7K7lK0mNBd8MbR38gO0AzNujjoQj8Xme7xeNiSH78q3899%2BIuJe5TPVjx3TivM%2BOHJZQzutW05m%2BIq2Qn%2Bl5g%2B4QSjzgGz%2BNueBTBh2Ht%2Ft2cAQQ5jDzi%2Fk5WCXEjWNA7LYOPvJZFeBiWgfUtC%2FdtLCjdztLLmAVceK07xEL9XKHVTQFMWLc8Mbv%2FDFVBSdDlzWgn%2F5uCrRhmzwYaivSwElZ6vxelnaNKEFSg7JiTYKKLuQ0pqdNV1JvOJkgKJHIFomZ4PYsItvJg7zaOCVBggwszQD1NX%2B5S4nQ%2BX0ypWE%2Futs2EStOBuTEddbU3QFGrFKlxxj%2B1S7gK2k4dhLb1Vwj%2BoW8I4DiDjDCiovZBjqkATEW8pJHgOgAjEom7NNys3zSFOZJDvCvomLj%2FqXJx%2BTm%2BtAcfKwQZ9cpsQc%2B4YyeygwXW2lLWhoWp%2FgQ4wNuGFFjdbu0hPn8Oc1gvn69Ml%2FBmgFJUD1al8Z8McbgmWAfyS1JixDxDLTALH16ouDvMpjldF6NlEd4M7SOq00Wc52pV18pDzd5WhvR0PTefub9A5%2FdhjkqyQHPpZtTiEUYyzwEEMD2&X-Amz-Signature=e9003c2c6950acdf7456a4cf4c4697fd582f227c7ab8970d951d80f4b4cc1ac0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5fec356989482350&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RLMYT52P%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T183919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC7QCeV5%2F8G1AWJvAZpy1EBxPvp3erJdhXULt1Ed1QHZQIhAOb7FDhuIS2cicXhbWxBf%2BTtM%2BDr2zZsVD3vnIH6UzuHKogECKH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwumaV28pdp9P%2BLTMAq3AMUkNk1IrOFUBDE29l51qun5zAVX4u4UvL4AB1L%2BJS7faezU%2BrAMCLfr7XlTZjsLlozlzYtj3hhRANjLTaPrsRYOwpzNBGiX1F07UMpB1ueeauvuGTy8XaS%2FXzZilqYQOLg7AYLfzviV6RFqqHIlqW%2B%2FlPQVYqCGZfudmg3kTUXCCc%2BU2CCnE6v0%2Fl1VdnpYN7Ddl1QEvdL7u1oTSJn1mkqOE0jscdXEKxLLbXPf2HcUQrimvxn62IdnxaI4C%2BLFgLtqV%2BxPFr9clqjfPdAcPRqtlif7K7lK0mNBd8MbR38gO0AzNujjoQj8Xme7xeNiSH78q3899%2BIuJe5TPVjx3TivM%2BOHJZQzutW05m%2BIq2Qn%2Bl5g%2B4QSjzgGz%2BNueBTBh2Ht%2Ft2cAQQ5jDzi%2Fk5WCXEjWNA7LYOPvJZFeBiWgfUtC%2FdtLCjdztLLmAVceK07xEL9XKHVTQFMWLc8Mbv%2FDFVBSdDlzWgn%2F5uCrRhmzwYaivSwElZ6vxelnaNKEFSg7JiTYKKLuQ0pqdNV1JvOJkgKJHIFomZ4PYsItvJg7zaOCVBggwszQD1NX%2B5S4nQ%2BX0ypWE%2Futs2EStOBuTEddbU3QFGrFKlxxj%2B1S7gK2k4dhLb1Vwj%2BoW8I4DiDjDCiovZBjqkATEW8pJHgOgAjEom7NNys3zSFOZJDvCvomLj%2FqXJx%2BTm%2BtAcfKwQZ9cpsQc%2B4YyeygwXW2lLWhoWp%2FgQ4wNuGFFjdbu0hPn8Oc1gvn69Ml%2FBmgFJUD1al8Z8McbgmWAfyS1JixDxDLTALH16ouDvMpjldF6NlEd4M7SOq00Wc52pV18pDzd5WhvR0PTefub9A5%2FdhjkqyQHPpZtTiEUYyzwEEMD2&X-Amz-Signature=e0df0fe6190843ced3e2c48e8c4219307b519a4ecb7dfe57fabbaffc72faa6c2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d78e18924f1370a9&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667IIN5EVR%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T183919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDnWlWEwtmC5NpRNRZvEUBa7tOm77Bx%2B6bObS0Ml2sVoAiEA%2BFfYvvcWdHbZVabizu%2Fxca%2B15UTTg6SY1txgrlNwKUcqiAQIof%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGWFmOeA1PyCrT5bNSrcAwnW9sxBAv3MwzExsAqw6jRj0S9HNjywU5MAoRwfy2EGSMUY0epYayXkw%2FPYlESRbrEn1U%2B5eDRbntEANMsYxsGXqxz2MaFXuhhvVa2utmhYNuInfnbNir0jr08npg0lXx2lAniKDdfdkGoMUVxlKRGGiWojB43dfop7c8zrXX8jRM%2FP%2F2QMiR3vaTF9F4Fbj%2BZp4FpukvDGly89G%2FAoB9EE4X2GMxx71cYJt1paDvuiguU3A3ksszBHvzOnb7OMXqEP07KON2XV2RbxJ8eoF0IMl3dKBaQJKVeErFcuNYIQL%2BHbbL0liFSUCrtbn9SFMtiyiNi5KRY5QI37OVeHot7rIaj5ZDklZ41%2Bse2P8g7L8V7Us4azLPT4%2BqIRN0bn0w9DRJ2SR7qrdhT85SQl%2ByfMMP3gboVZVMC38hZq3bSiziqK6upv8xjgZdDBgA23REy%2FiWM6s3wgTGtHsxf78udFY4I8UTOhHsmPGbPw3NZR3DCiMbJqp0XrVnfE%2FpqyUDpeEy7sjlwnvjGZMtWVf3Nc%2B%2FiQIdbmeI9ehGVU1VKZ%2FbR9pap4BCqck0ShHjwvPWweDmPLQcGhwUyQ5%2FvgqzGGEcyaiPFg1rdV7nKBbHVze8Jq6jqVx7m7%2Fvm8MOaJi9kGOqUBMShcskNk4llulYozDfsJTmH9Cfk741rbxIQxng6DCfltbjQON3G8kpT0KqpL5HkzQ%2Bw8FNE%2F%2F0j774%2F%2Bv4CyCcC6Q1jTgntWCLpc1475xBZwupAP8KGkI9aoja7ZTpCW873Xgq1syWgdVmnWxPTbk29vd3lQmqm4ZFmMimpT0hNDOlkJx58J7%2BzIr7xItOG1aAXmV74hXLEMdarFoaUuTz%2FzhHbW&X-Amz-Signature=14bb681824cce3f5001dc43bea8d2c5a4d2230f8f33baacc53baa9e1d1f4eb01&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d1147527c61b7b4a&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R2F2U7BE%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T183919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDDDefs2MZh8R4COvp%2B6uVwiqAOalAtMcwLHVgdapAE5QIgIFjPoYilqTpyDIqr0OHTT6AH2ZOyHguiMQvWSNsh71wqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMHcD%2BtY5xcD4i6fHSrcA%2Fbavj7Qj5NQG55YPzdMtCCB1GMaBzD1zM32RXFoXA0IOKXFKs9se4XESnGoo4qBeL8X5EqgFDm8SbbwHBiu8v0K8NZNYUZHj55GPCqEMaWv%2F4Lre54mE2YyALKnoQAAlDFifZKDgU3rdtVMO0sqSqdUjEgpUbM6Hiv9uSQt%2FCVRPZyvAeI3V7L0QYOLdnEz%2FSkocJ9RTmN0yXxo7roTXFg7b4D8c4h3vBr4L4A9AK9sbzjI4niibIbrR%2B0qXchdJLeYI0%2BeEfmf9VPO%2BdxlxmxAg9CJmohDRX6p3U4Xkci7bTkx8nUPQehyPPrYJjC%2By0zrWxgcIdIp9uVCwXXe6iXCCe0lZpn%2B8Emm4BueNVBAowY2zMt%2FPDitodqf3hpL%2FcR0l2EJsKOON4JWtPJxoYfv%2BuXw3%2BoREmPeNvBtSxI1dHWcBeLL3GnL1o31yMA9k%2BWDbwe2XyoXG1AbPei%2FUuIoM76mVMdVan8gzq1LkUAS7cRvF3onRAdQaMSkn9Cfuk0sFje0%2FGcxx5MlX2rWxmI4qvT%2Bw28W0lvt9BuehUSwBE9tm7BtdxG63j1ZjHJrPpoH5gBJyVKYJmx0Qm0XDGDWawyWLcrqAt6283g%2FZ1WQz5wM948D%2F6sAsDfMMOWMi9kGOqUBfy8DsCWPK0DReaYe3sr3s5tApGab38%2BIC0P0NhE7m4uV5FC5aoNZyKLKj%2BPUo2ijbfbWHalOQiXsgBUQdao73BPkXwb538oxfw5QUFMBYUK9MyEbhTfXZxeULHksGewZrJK46uVARUs6GYDnFklWhCXWaIpd6bSaBHaTBTm%2F2RJOoM2RTy%2FdJ0Ue1BOVXPWymfuJXSi69zFHg0NFISOk%2F3%2F3vh%2Bk&X-Amz-Signature=418bdf7e18b87d704f41d0fe38b8b02cd581c6ffe5d416e1dba3968696d64457&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=00d4c3719a75b5b2&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R2F2U7BE%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T183919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDDDefs2MZh8R4COvp%2B6uVwiqAOalAtMcwLHVgdapAE5QIgIFjPoYilqTpyDIqr0OHTT6AH2ZOyHguiMQvWSNsh71wqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMHcD%2BtY5xcD4i6fHSrcA%2Fbavj7Qj5NQG55YPzdMtCCB1GMaBzD1zM32RXFoXA0IOKXFKs9se4XESnGoo4qBeL8X5EqgFDm8SbbwHBiu8v0K8NZNYUZHj55GPCqEMaWv%2F4Lre54mE2YyALKnoQAAlDFifZKDgU3rdtVMO0sqSqdUjEgpUbM6Hiv9uSQt%2FCVRPZyvAeI3V7L0QYOLdnEz%2FSkocJ9RTmN0yXxo7roTXFg7b4D8c4h3vBr4L4A9AK9sbzjI4niibIbrR%2B0qXchdJLeYI0%2BeEfmf9VPO%2BdxlxmxAg9CJmohDRX6p3U4Xkci7bTkx8nUPQehyPPrYJjC%2By0zrWxgcIdIp9uVCwXXe6iXCCe0lZpn%2B8Emm4BueNVBAowY2zMt%2FPDitodqf3hpL%2FcR0l2EJsKOON4JWtPJxoYfv%2BuXw3%2BoREmPeNvBtSxI1dHWcBeLL3GnL1o31yMA9k%2BWDbwe2XyoXG1AbPei%2FUuIoM76mVMdVan8gzq1LkUAS7cRvF3onRAdQaMSkn9Cfuk0sFje0%2FGcxx5MlX2rWxmI4qvT%2Bw28W0lvt9BuehUSwBE9tm7BtdxG63j1ZjHJrPpoH5gBJyVKYJmx0Qm0XDGDWawyWLcrqAt6283g%2FZ1WQz5wM948D%2F6sAsDfMMOWMi9kGOqUBfy8DsCWPK0DReaYe3sr3s5tApGab38%2BIC0P0NhE7m4uV5FC5aoNZyKLKj%2BPUo2ijbfbWHalOQiXsgBUQdao73BPkXwb538oxfw5QUFMBYUK9MyEbhTfXZxeULHksGewZrJK46uVARUs6GYDnFklWhCXWaIpd6bSaBHaTBTm%2F2RJOoM2RTy%2FdJ0Ue1BOVXPWymfuJXSi69zFHg0NFISOk%2F3%2F3vh%2Bk&X-Amz-Signature=84024daf0377d58aed909a2b30d17dd42d34082a79bd935af1661a65cc3113b1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cd75f818971dee7e&x-notion-source=api)


</details>

<details>
<summary>[Equal Sum Partition](https://leetcode.com/problems/partition-equal-subset-sum/description/) - Given an array, return true if it can be divided into two subsets with equal sum?</summary>
- For equal sum equation becomes 2s = S where S is the target sum. s = S/2. If there is a subset equal to S/2 then the array can be divided into two subsets of equal sum. Same as Subset Sum Problem.

</details>

<details>
<summary>[Perfect Sum Problem](https://www.geeksforgeeks.org/problems/perfect-sum-problem5633/1) - Given an array, return the number of subsets with sum equal to target S</summary>
- When we needed to max profit we did max (include, exclude)
- When we needed to find if a subset exists, we did OR (include, exclude)
- To find the count we would do SUM(include, exclude) results and we return 1 whenever we find a subset so that all the 1s count.

</details>

<details>
<summary>[Minimum Subset Sum Difference](https://www.geeksforgeeks.org/problems/minimum-sum-partition3317/1) - Given an array, return the minimum possible difference between two subset sums</summary>
- We need to minimise abs(s1-s2) where s1 & s2 are two valid subset sums. s1+s2 = total sum of array
- Min abs(s1-s2) can be 0. Start from there.

</details>

<details>
<summary>WHAT TO DO WHEN WE HAVE 0s in the subset? How does the Base Condition change then?</summary>

With 0s or duplicates, specially when counting subsets, we need to account for all possible options. Example for a sum 0 the possible subsets can be not only a { } but also {0}, {0,0} 
Meaning we cannot just return from a branch when we see sum==0, go down till n==0 also and return 1 for that. 


```c++
if(n==0) return sum==0?1:0;
```


</details>

<details>
<summary>[Partitions with Given Difference](https://www.geeksforgeeks.org/problems/partitions-with-given-difference/1) - Given array, partition it into s1, s2 such that diff between them is d. Count number of such subsets.</summary>

s1+s2 = S (total Sum)
s1-s2 = d
2s1 = S + d         therefore we need count of s1s which equals (S+d)/2


</details>


### Resources

- [https://www.youtube.com/watch?v=nqowUJzG-iM&list=PL_z_8CaSLPWekqhdCPmFohncHwz8TY2Go](https://www.youtube.com/watch?v=nqowUJzG-iM&list=PL_z_8CaSLPWekqhdCPmFohncHwz8TY2Go)

### Notes (use sparingly!)

- Start with Recursive solution which is Base Condition + Choice Diagram (include/exclude)
- For Top-Down start with initialising matrix with base condition
- Convert the recursive hypothesis into a formula to fill up the remaining matrix
