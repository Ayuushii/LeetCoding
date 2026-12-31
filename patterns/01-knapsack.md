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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667Y6NZAHJ%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T155909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJIMEYCIQDCHMJwxNkRGeS5avw0PLLcNiYccNxgpE1LV4dCMZR%2BdwIhAIyl0LExYrScBZZpDFRNcF6%2FC4yQ7RhF0CVee03tq3NSKo4ECAMQABoMNjM3NDIzMTgzODA1IgysRNdt7U7AWKPomXwq6wPEGIR%2BL9LWbDvw%2FeMzJ1oqo0r3pxfwNKdpL5GgjBPQODjWKCYwEunuhvnOD6SjTiIwqeOCgz2mrljCQ%2F8ZxVqi4kD7UhvA%2BrAVqalc48OK%2Brw3AfzeO6EPeWkU92ud9PMZkVr7Kc%2BZvQHuamUu2f6KKl9%2FBwcj%2BHzB3j1%2BKzKrnOAw6J%2Bi4AmWjePOy4xX4xWt1t88bQuwEeCcwQlFnoNe%2F1WPH7IXxxIpJlRRscRP6whSvNbPcCnpmoWbxQ%2Bn0UDqYVO1K39pgkqYoyK%2F4nqUUpAV4bv7a7McUW4qKSImnP%2B45Xragtc4hixBSj81hVKbN7lTAaCyYFDPdIqiVA1oHHawfbfNWEi7R7a2BwQ%2FUtycEbwjOK5%2FC3wwb%2B95DMbRPiPrw4EUyO6fLLX5u%2F1wn6HQN68McqkslBpLwXT9JbVpgFtGAturEOYETViGFGmETaXv4zxyGDn2WZw1If2LJK1zzXoq8CHrYbwpA9DawCA7n20GLUW68Sc6UcaE5AGZcoJ9rqPEj5RRDJs0yVJzLxcbLQnDEsPRqKYpVhZpeJpt%2BVcHdVE8Fvu%2FUg5a12LA%2BPuURil1LYlPLNjVlM29PUcy4LcKfA3smqchHns7Yzk1cPw8nEEooYUAl3whWVLeluSplwXJ2jcB7TCO4NjZBjqVARdWc3xtyLDdc9rb5ZwoWSH8%2FqtNqKFddfjsCfkGzxamPnqY1pVVe5H4vnVkJe8fuqbBcrJ%2BweuPDW3zMM6g4uSb%2BpdXg4imWrkf6B%2FhkhVrTYSRfkDj6F%2BGabfvYXmzzNWnmaZZB%2FleEQJjg0gF6gVy%2Ba%2FscQv1BvjZ9DwAiYrledWNiI9w0RQipFSrtUDbcE5gLIqL&X-Amz-Signature=88b12e4144931572c3f42cf9bff1a18aa84f1cfed217c7f6ebde71936993b48a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=472d3131d4db37d4&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667Y6NZAHJ%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T155909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJIMEYCIQDCHMJwxNkRGeS5avw0PLLcNiYccNxgpE1LV4dCMZR%2BdwIhAIyl0LExYrScBZZpDFRNcF6%2FC4yQ7RhF0CVee03tq3NSKo4ECAMQABoMNjM3NDIzMTgzODA1IgysRNdt7U7AWKPomXwq6wPEGIR%2BL9LWbDvw%2FeMzJ1oqo0r3pxfwNKdpL5GgjBPQODjWKCYwEunuhvnOD6SjTiIwqeOCgz2mrljCQ%2F8ZxVqi4kD7UhvA%2BrAVqalc48OK%2Brw3AfzeO6EPeWkU92ud9PMZkVr7Kc%2BZvQHuamUu2f6KKl9%2FBwcj%2BHzB3j1%2BKzKrnOAw6J%2Bi4AmWjePOy4xX4xWt1t88bQuwEeCcwQlFnoNe%2F1WPH7IXxxIpJlRRscRP6whSvNbPcCnpmoWbxQ%2Bn0UDqYVO1K39pgkqYoyK%2F4nqUUpAV4bv7a7McUW4qKSImnP%2B45Xragtc4hixBSj81hVKbN7lTAaCyYFDPdIqiVA1oHHawfbfNWEi7R7a2BwQ%2FUtycEbwjOK5%2FC3wwb%2B95DMbRPiPrw4EUyO6fLLX5u%2F1wn6HQN68McqkslBpLwXT9JbVpgFtGAturEOYETViGFGmETaXv4zxyGDn2WZw1If2LJK1zzXoq8CHrYbwpA9DawCA7n20GLUW68Sc6UcaE5AGZcoJ9rqPEj5RRDJs0yVJzLxcbLQnDEsPRqKYpVhZpeJpt%2BVcHdVE8Fvu%2FUg5a12LA%2BPuURil1LYlPLNjVlM29PUcy4LcKfA3smqchHns7Yzk1cPw8nEEooYUAl3whWVLeluSplwXJ2jcB7TCO4NjZBjqVARdWc3xtyLDdc9rb5ZwoWSH8%2FqtNqKFddfjsCfkGzxamPnqY1pVVe5H4vnVkJe8fuqbBcrJ%2BweuPDW3zMM6g4uSb%2BpdXg4imWrkf6B%2FhkhVrTYSRfkDj6F%2BGabfvYXmzzNWnmaZZB%2FleEQJjg0gF6gVy%2Ba%2FscQv1BvjZ9DwAiYrledWNiI9w0RQipFSrtUDbcE5gLIqL&X-Amz-Signature=e6d5eeec97fb83232d5660ebee77751566f7d6f691fd8c1ae4482853b1dee4fd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d13aa481970fe14f&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667Y6NZAHJ%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T155909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJIMEYCIQDCHMJwxNkRGeS5avw0PLLcNiYccNxgpE1LV4dCMZR%2BdwIhAIyl0LExYrScBZZpDFRNcF6%2FC4yQ7RhF0CVee03tq3NSKo4ECAMQABoMNjM3NDIzMTgzODA1IgysRNdt7U7AWKPomXwq6wPEGIR%2BL9LWbDvw%2FeMzJ1oqo0r3pxfwNKdpL5GgjBPQODjWKCYwEunuhvnOD6SjTiIwqeOCgz2mrljCQ%2F8ZxVqi4kD7UhvA%2BrAVqalc48OK%2Brw3AfzeO6EPeWkU92ud9PMZkVr7Kc%2BZvQHuamUu2f6KKl9%2FBwcj%2BHzB3j1%2BKzKrnOAw6J%2Bi4AmWjePOy4xX4xWt1t88bQuwEeCcwQlFnoNe%2F1WPH7IXxxIpJlRRscRP6whSvNbPcCnpmoWbxQ%2Bn0UDqYVO1K39pgkqYoyK%2F4nqUUpAV4bv7a7McUW4qKSImnP%2B45Xragtc4hixBSj81hVKbN7lTAaCyYFDPdIqiVA1oHHawfbfNWEi7R7a2BwQ%2FUtycEbwjOK5%2FC3wwb%2B95DMbRPiPrw4EUyO6fLLX5u%2F1wn6HQN68McqkslBpLwXT9JbVpgFtGAturEOYETViGFGmETaXv4zxyGDn2WZw1If2LJK1zzXoq8CHrYbwpA9DawCA7n20GLUW68Sc6UcaE5AGZcoJ9rqPEj5RRDJs0yVJzLxcbLQnDEsPRqKYpVhZpeJpt%2BVcHdVE8Fvu%2FUg5a12LA%2BPuURil1LYlPLNjVlM29PUcy4LcKfA3smqchHns7Yzk1cPw8nEEooYUAl3whWVLeluSplwXJ2jcB7TCO4NjZBjqVARdWc3xtyLDdc9rb5ZwoWSH8%2FqtNqKFddfjsCfkGzxamPnqY1pVVe5H4vnVkJe8fuqbBcrJ%2BweuPDW3zMM6g4uSb%2BpdXg4imWrkf6B%2FhkhVrTYSRfkDj6F%2BGabfvYXmzzNWnmaZZB%2FleEQJjg0gF6gVy%2Ba%2FscQv1BvjZ9DwAiYrledWNiI9w0RQipFSrtUDbcE5gLIqL&X-Amz-Signature=0adc9e9da5d2a57158c731eda34bdfbc1ef003d88ae1e1cd4f0a2cf6d82b5a4b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=abfa011dfa574e1d&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZQVSRYRG%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T155909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJIMEYCIQCbDc1Cr8L8dewJfBOdqF5rx34QmcWgtxJ%2BRfsLMuLUEQIhAJ%2BQqJ95RFWFeeFn7619A%2F69E3ZNe1XNlx61Nm4ioI9vKo4ECAQQABoMNjM3NDIzMTgzODA1Igz3v1Gt8t8%2BY1fRPHsq6wM90XwPuVLk6gk8NW0C7rj4dDsCHV3DFp3EtcKVkASxMLNAdrJ5MImIpjYMnV50M1ApnRcnencMdisrzaTWq8j9KYQuTbJskWtYQzdUfHE8oJddPDar2eHDuHbw9xdufJqGu5q3jks6H%2FB45%2Baf2QUOUD4ON1bIPPyfUFaklygXMclxDSsM2Udtoy9%2F9ooS%2BDsJMIXd3OsuRLGTntuY7mfmJFVtkzkhOL55%2BdGBOPQC%2FciS7JAM7h86kB2nmbOWgnidIRbf%2BEgcPt1m4TQmJX%2F3FyPoG1UyyWJ5tQcEWWQiii8UMgXOsdSoEgumBz0y19kPWXqY8unE6E5hVMYW17oLQLtUMwOaC%2FEnqXzk19ZBqIryZAkEXuYde3RUlZXstLvS40TVo%2BxUMnDtJhWEyvevp%2BwnNzs1IGDOd%2FZkh%2BQyy2%2F8W4DB65D3hADMzsMWr4kN1rfxh9IeQgRmcSWCezEmiuwJs4KZrgDAWxYTzfhTPUV9gIuThYxJlW8jVLtg6GvqsIJlrijkbkRAqhRtRswF661lWS0e6pq7V57rxKX9rXjE%2BbodeG8YFtlXEYG7BR75JLUTu6n713hf%2FqaeKhyn4JrBrSY%2FT8F2NLLHFYoAtrnJ9qHm577Ma2su0ifeG4FPOilaWYNiBgUsTTDq7NjZBjqVAXs70PfMlthtb8EAiW%2BUxnzf6y4SgCVRbDMN%2BXQYzOBvTwpdH90Art1ZPVmMhAXCRhBe7%2FVwKg3pCAeqJH9ZdriHEdgAskT0dEeZWflCsQbSZSQ79cEVFyIsgKYNJXJ%2BXlbJ7pM8RLVumUyhy%2Fq83BPepmq0fw6ylIXllQpmF74DBrE%2B%2FQIhx7Bwo%2FXw2MnCkUOh9Wq7&X-Amz-Signature=66dd59097e2270119d57dc8362eb992b7505c6c7e6c28b20db807bf5e7861b1c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=58f9401b3a1af0c4&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZQVSRYRG%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T155909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJIMEYCIQCbDc1Cr8L8dewJfBOdqF5rx34QmcWgtxJ%2BRfsLMuLUEQIhAJ%2BQqJ95RFWFeeFn7619A%2F69E3ZNe1XNlx61Nm4ioI9vKo4ECAQQABoMNjM3NDIzMTgzODA1Igz3v1Gt8t8%2BY1fRPHsq6wM90XwPuVLk6gk8NW0C7rj4dDsCHV3DFp3EtcKVkASxMLNAdrJ5MImIpjYMnV50M1ApnRcnencMdisrzaTWq8j9KYQuTbJskWtYQzdUfHE8oJddPDar2eHDuHbw9xdufJqGu5q3jks6H%2FB45%2Baf2QUOUD4ON1bIPPyfUFaklygXMclxDSsM2Udtoy9%2F9ooS%2BDsJMIXd3OsuRLGTntuY7mfmJFVtkzkhOL55%2BdGBOPQC%2FciS7JAM7h86kB2nmbOWgnidIRbf%2BEgcPt1m4TQmJX%2F3FyPoG1UyyWJ5tQcEWWQiii8UMgXOsdSoEgumBz0y19kPWXqY8unE6E5hVMYW17oLQLtUMwOaC%2FEnqXzk19ZBqIryZAkEXuYde3RUlZXstLvS40TVo%2BxUMnDtJhWEyvevp%2BwnNzs1IGDOd%2FZkh%2BQyy2%2F8W4DB65D3hADMzsMWr4kN1rfxh9IeQgRmcSWCezEmiuwJs4KZrgDAWxYTzfhTPUV9gIuThYxJlW8jVLtg6GvqsIJlrijkbkRAqhRtRswF661lWS0e6pq7V57rxKX9rXjE%2BbodeG8YFtlXEYG7BR75JLUTu6n713hf%2FqaeKhyn4JrBrSY%2FT8F2NLLHFYoAtrnJ9qHm577Ma2su0ifeG4FPOilaWYNiBgUsTTDq7NjZBjqVAXs70PfMlthtb8EAiW%2BUxnzf6y4SgCVRbDMN%2BXQYzOBvTwpdH90Art1ZPVmMhAXCRhBe7%2FVwKg3pCAeqJH9ZdriHEdgAskT0dEeZWflCsQbSZSQ79cEVFyIsgKYNJXJ%2BXlbJ7pM8RLVumUyhy%2Fq83BPepmq0fw6ylIXllQpmF74DBrE%2B%2FQIhx7Bwo%2FXw2MnCkUOh9Wq7&X-Amz-Signature=9e5894d9fc7487d7c32c12127391abe54d9efc274ab5047d5d0060c53ec943d0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a0e5aa86eb433504&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZQVSRYRG%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T155909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJIMEYCIQCbDc1Cr8L8dewJfBOdqF5rx34QmcWgtxJ%2BRfsLMuLUEQIhAJ%2BQqJ95RFWFeeFn7619A%2F69E3ZNe1XNlx61Nm4ioI9vKo4ECAQQABoMNjM3NDIzMTgzODA1Igz3v1Gt8t8%2BY1fRPHsq6wM90XwPuVLk6gk8NW0C7rj4dDsCHV3DFp3EtcKVkASxMLNAdrJ5MImIpjYMnV50M1ApnRcnencMdisrzaTWq8j9KYQuTbJskWtYQzdUfHE8oJddPDar2eHDuHbw9xdufJqGu5q3jks6H%2FB45%2Baf2QUOUD4ON1bIPPyfUFaklygXMclxDSsM2Udtoy9%2F9ooS%2BDsJMIXd3OsuRLGTntuY7mfmJFVtkzkhOL55%2BdGBOPQC%2FciS7JAM7h86kB2nmbOWgnidIRbf%2BEgcPt1m4TQmJX%2F3FyPoG1UyyWJ5tQcEWWQiii8UMgXOsdSoEgumBz0y19kPWXqY8unE6E5hVMYW17oLQLtUMwOaC%2FEnqXzk19ZBqIryZAkEXuYde3RUlZXstLvS40TVo%2BxUMnDtJhWEyvevp%2BwnNzs1IGDOd%2FZkh%2BQyy2%2F8W4DB65D3hADMzsMWr4kN1rfxh9IeQgRmcSWCezEmiuwJs4KZrgDAWxYTzfhTPUV9gIuThYxJlW8jVLtg6GvqsIJlrijkbkRAqhRtRswF661lWS0e6pq7V57rxKX9rXjE%2BbodeG8YFtlXEYG7BR75JLUTu6n713hf%2FqaeKhyn4JrBrSY%2FT8F2NLLHFYoAtrnJ9qHm577Ma2su0ifeG4FPOilaWYNiBgUsTTDq7NjZBjqVAXs70PfMlthtb8EAiW%2BUxnzf6y4SgCVRbDMN%2BXQYzOBvTwpdH90Art1ZPVmMhAXCRhBe7%2FVwKg3pCAeqJH9ZdriHEdgAskT0dEeZWflCsQbSZSQ79cEVFyIsgKYNJXJ%2BXlbJ7pM8RLVumUyhy%2Fq83BPepmq0fw6ylIXllQpmF74DBrE%2B%2FQIhx7Bwo%2FXw2MnCkUOh9Wq7&X-Amz-Signature=0f5935ab747f86836008d77a2aa70377cd95f67b4f75ab967dad365f75f6d0c9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=afbf5bbf1fefd2cd&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZQVSRYRG%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T155909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJIMEYCIQCbDc1Cr8L8dewJfBOdqF5rx34QmcWgtxJ%2BRfsLMuLUEQIhAJ%2BQqJ95RFWFeeFn7619A%2F69E3ZNe1XNlx61Nm4ioI9vKo4ECAQQABoMNjM3NDIzMTgzODA1Igz3v1Gt8t8%2BY1fRPHsq6wM90XwPuVLk6gk8NW0C7rj4dDsCHV3DFp3EtcKVkASxMLNAdrJ5MImIpjYMnV50M1ApnRcnencMdisrzaTWq8j9KYQuTbJskWtYQzdUfHE8oJddPDar2eHDuHbw9xdufJqGu5q3jks6H%2FB45%2Baf2QUOUD4ON1bIPPyfUFaklygXMclxDSsM2Udtoy9%2F9ooS%2BDsJMIXd3OsuRLGTntuY7mfmJFVtkzkhOL55%2BdGBOPQC%2FciS7JAM7h86kB2nmbOWgnidIRbf%2BEgcPt1m4TQmJX%2F3FyPoG1UyyWJ5tQcEWWQiii8UMgXOsdSoEgumBz0y19kPWXqY8unE6E5hVMYW17oLQLtUMwOaC%2FEnqXzk19ZBqIryZAkEXuYde3RUlZXstLvS40TVo%2BxUMnDtJhWEyvevp%2BwnNzs1IGDOd%2FZkh%2BQyy2%2F8W4DB65D3hADMzsMWr4kN1rfxh9IeQgRmcSWCezEmiuwJs4KZrgDAWxYTzfhTPUV9gIuThYxJlW8jVLtg6GvqsIJlrijkbkRAqhRtRswF661lWS0e6pq7V57rxKX9rXjE%2BbodeG8YFtlXEYG7BR75JLUTu6n713hf%2FqaeKhyn4JrBrSY%2FT8F2NLLHFYoAtrnJ9qHm577Ma2su0ifeG4FPOilaWYNiBgUsTTDq7NjZBjqVAXs70PfMlthtb8EAiW%2BUxnzf6y4SgCVRbDMN%2BXQYzOBvTwpdH90Art1ZPVmMhAXCRhBe7%2FVwKg3pCAeqJH9ZdriHEdgAskT0dEeZWflCsQbSZSQ79cEVFyIsgKYNJXJ%2BXlbJ7pM8RLVumUyhy%2Fq83BPepmq0fw6ylIXllQpmF74DBrE%2B%2FQIhx7Bwo%2FXw2MnCkUOh9Wq7&X-Amz-Signature=1ce051dfc91d7ea9fb48d55d3f70321adc75eeb9f05f7a33d9610d2041584d29&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5436174574e1fe77&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466425OVETO%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T155910Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJHMEUCICQGz9rv0%2BiZt90Ijh7e98WcfDYbumcWO1UolMtL5qQBAiEAk9B5Y94HAfVSNod7jlwmAGdrjnrgbbS%2F%2BRYKHsaHs7wqjgQIBBAAGgw2Mzc0MjMxODM4MDUiDBnLLvwJx9d9pl5lwSrrA8btGjz2HOSBRvZ2P1qiFdbSLMVoTrgV5hWfUfpqRy3QSokjdwP0eNjaU4LPM%2FpEG6w5olzsD%2FkHDAc6jbdbpr1aKi6t9Lav8YropKoAAlkMPP9Z2zv%2BvTSTycISOvdbhepWPvAuApgh%2BH6%2B%2FrHZdbYPjUftIyTi9fuqZjXngFh1rY4aLQtM5b1X44xin3mdVkorRh77iTaBPyGal68e0q%2F81jysvPrT1vIjLQWiJQDp25gua5DYe3%2FG48bOeTHJF64fUPEXkgGVxJT%2FvedvG6mfNUokCAH6dh57V%2F7lcPYi7sgEXWfpE46ZEO0DtfZKMjglAl6QdYVN1gKVUfInaU4AiozJUE3lyLJqI0zjydPSc6eOUaXg6skkDDKy33BvQcto%2BQnNQCAyjvF%2FPpRwMtvy%2BSHEej2dMtYo0hjtyHmwfNw5macbPrY0WYT3MdRvpaTlGICRJMVoC%2FiNTpi39XnlstXSJAHBIrF81Zz4PnEFLPWBSHHNoe2qweexYgB2WkuY9vqs%2Bm6THeLEI7D7QQ20lUGAuGXFPAGZ%2B%2FuPCFNRMi7P71pyfdyMSNHdUMsEwC7rcUgozso79Fcuon5GHv0XbHnz0Ftx6MqBo95EwTzRblTKrxc4cSpsugdfnQKeXuvMiSo%2Bk8jmTWJdMIbr2NkGOpYBB7Q91O1%2B2acLCxbAWz1xWi9KxsC1Ce7vLMGtw0EXPlbK%2Bi%2BMaKleLyvId8QbWXfmai5lJafl%2BhnpRDI3UDVH67YMiZe1IXlKxD1SIXC6HN66eiN7XUlYdAgZ59z4qkguZNnaV8%2F%2FYxieyiYFS9KLj7JznFZ8rXKFowQAx%2B4dzGEa72wIQ9%2Fc2ba%2ByU3nxDUsqVyAYvPt&X-Amz-Signature=1ca01f79bd64faf15971532cd48249c774fb8fc0b582b606eaf137caa73b23d0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=943133ce860848e9&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QHD4XLD7%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T155910Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDwaCXVzLXdlc3QtMiJHMEUCIQCEKI%2FRcrckURuo2NjDazJ5f%2BoOZedBnzohJUGr3glPxwIgeSlcE0%2FkMq4f9jxunncHXYmEw4zSSh0OMEXBy6VFvA8qjgQIBBAAGgw2Mzc0MjMxODM4MDUiDHIAaRxn%2BO6FmYn%2FzyrrA2XgrLPy9Ba%2Bcf0jEVne9ZyALElrk23KKf4kiB1JzMgROeVxad91%2Fb6pwNnscgs8CFTyB6T60A%2FOuyEK%2FnIePxkMXK2H%2BGPTClP0VKjr1oiAAJ9dGm%2FJ7%2FLGx%2Bj0zwN3P0djEM%2FhONhYP9qgOmsJeUF3BLM05zMMvJcTl46JDpNodWA1gfP9uv0eVmdtzRmgh5iGw86LoHYC9k1itvkgH%2F2k8JqWfJHPxD1NJ%2FU9X0%2FXg3Dq90eUiFRHKyjf13n%2B1CYjIxpdswZ8%2FN6lVEmUsYyjvpKPFUA4bvkXHF5oRWz9XnWlGNep5gipApU4qbsZYlVo0My0%2BrT4wgg6eRtItMvkeS6aysRHalFvHVAms6cZbakhusiJ80yZaanGq5hrQl447htVkG0Fls3NWXHb7IXJsxNXj77tN6rmBwybQ7APYM3r6Nhpcxtldk74rbcqsBXf%2F%2FdZNnau5nZagDL3sjVsobcJzsOi8PqCBrRPIkGVtFnzKhR2L15jH%2BYUo54707VQZDQEWoKF%2FTaylemvi2jTXgfR3611gTXDOXM0CKOWgJZxj28ib2aJTxyRUqoS%2B5AD2LW9CVrGZeEaNp32iACFesIIg4WVFNTteutnsmBJFM%2Flou7h56T9twBqMA7Do9q3BXxovdsBJmrAMOb02NkGOpYBiQRbEkEpWBdx%2BZsCqhGvMQ2NT6oJYI1cTonAAm2PdmZu6AhdR1MxF6LZHNZSZ6Mo5FEIYHnTvY8LG71g%2BuvSWctnXpc8HpEZ2bjDMXA960v9FY5owRAnDzDO1i4ACsd1CTnApYdEeJg83qDSET7NYdeK9il7txWyvlO3tMcwV9YyY4PWi6VVTn1i%2FXfhWiW%2BMkYpn24i&X-Amz-Signature=fbea30eaebe9780ebcd57026ee6b6397f37d9542b021610ae0e1f0cdb5e62af7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7e144369f44685bc&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QHD4XLD7%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T155910Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDwaCXVzLXdlc3QtMiJHMEUCIQCEKI%2FRcrckURuo2NjDazJ5f%2BoOZedBnzohJUGr3glPxwIgeSlcE0%2FkMq4f9jxunncHXYmEw4zSSh0OMEXBy6VFvA8qjgQIBBAAGgw2Mzc0MjMxODM4MDUiDHIAaRxn%2BO6FmYn%2FzyrrA2XgrLPy9Ba%2Bcf0jEVne9ZyALElrk23KKf4kiB1JzMgROeVxad91%2Fb6pwNnscgs8CFTyB6T60A%2FOuyEK%2FnIePxkMXK2H%2BGPTClP0VKjr1oiAAJ9dGm%2FJ7%2FLGx%2Bj0zwN3P0djEM%2FhONhYP9qgOmsJeUF3BLM05zMMvJcTl46JDpNodWA1gfP9uv0eVmdtzRmgh5iGw86LoHYC9k1itvkgH%2F2k8JqWfJHPxD1NJ%2FU9X0%2FXg3Dq90eUiFRHKyjf13n%2B1CYjIxpdswZ8%2FN6lVEmUsYyjvpKPFUA4bvkXHF5oRWz9XnWlGNep5gipApU4qbsZYlVo0My0%2BrT4wgg6eRtItMvkeS6aysRHalFvHVAms6cZbakhusiJ80yZaanGq5hrQl447htVkG0Fls3NWXHb7IXJsxNXj77tN6rmBwybQ7APYM3r6Nhpcxtldk74rbcqsBXf%2F%2FdZNnau5nZagDL3sjVsobcJzsOi8PqCBrRPIkGVtFnzKhR2L15jH%2BYUo54707VQZDQEWoKF%2FTaylemvi2jTXgfR3611gTXDOXM0CKOWgJZxj28ib2aJTxyRUqoS%2B5AD2LW9CVrGZeEaNp32iACFesIIg4WVFNTteutnsmBJFM%2Flou7h56T9twBqMA7Do9q3BXxovdsBJmrAMOb02NkGOpYBiQRbEkEpWBdx%2BZsCqhGvMQ2NT6oJYI1cTonAAm2PdmZu6AhdR1MxF6LZHNZSZ6Mo5FEIYHnTvY8LG71g%2BuvSWctnXpc8HpEZ2bjDMXA960v9FY5owRAnDzDO1i4ACsd1CTnApYdEeJg83qDSET7NYdeK9il7txWyvlO3tMcwV9YyY4PWi6VVTn1i%2FXfhWiW%2BMkYpn24i&X-Amz-Signature=c5ba2d71af060fa944772418c0d36ac8b81fbeffe649d525460c8f84d403f152&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2ef4b1a2d86f8720&x-notion-source=api)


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
