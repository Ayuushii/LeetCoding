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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TRREV7K2%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T043051Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG5uwYPiEaaTIOT5CeP3fX9mFpW3AFrr0sa9WWpr%2FlA4AiEA6MEBmmFzKMovyHmgqRJn6objTfEL02sSWEhwtCKDzdQq%2FwMIfRAAGgw2Mzc0MjMxODM4MDUiDEd6NYTJrJMrF%2FG1NSrcA7hDG%2BQB72BZXLERAsBsW3gmoE8atvo9k3wpI2rE9sRNLL4iKyGXzvW8iY8inDZWvQdkv3rtlSk46%2Fwgr2TbE7%2Fhsx33IZL%2FnWzswlMrOUzEFvFmsN8M3mRWqyN5mrGHWIVY3Fred5zl7RE2iIQllQixKNj15undB96Y1k1pzzxmFA74wNvIGSBo%2BCxp4S1HdxuMXm2curLyDVUF2I35TxGfJ%2BFuKFpb0W31c0AOXhh3YdNNc%2BG36F7scwFqQpO8d%2F57ARKfwpUQfWBTNks3bov9%2BrH6BLuWMkQnS%2BR6%2BBrUFC5Q9%2B5xsdtoL4IRQQu%2By9tR4MiBx3tAnm0ferz%2FThGPMI9L7wZkuKx9mu6PMgd9ds70U7xV4E0Eqq78jQxQ3Kosq96xn1j0B2om3BgqW2HoIqeCZroMpC6TSQpze4fIkdYc%2FTayBfdKa9JsCHHMcBXqHvmLxWy8d8P2rNA9OTX5BwvV2T2L4LXZOJwdoXzbSpECsn2gGxQkzTHJBTlgkZziDg9WUi8Ji1k5eaRwOO1yYYIbq4DiW%2BJZsK%2BwWTQpJQqdIu4oEl5ZIMsBi6uIFPzL%2BnEan7cBK6NWyARkbihyjS%2BHbw5k4F7EiyJENpLCzvKXFz1vphoQczNKMP%2BBg9kGOqUBSw2ETU3DerZukBiUyY5oOXrZgw239nAL7M4uf56uuHCw0kkHsAzieAywSyfWkPDDr1wpOWhXyCwZp5JxB09F3uPizYQT4T5gAeMntOz5lPzqwWKInconDvTncziQCJgImdsGQcyuYZR7QkXNgvO3lB%2F9ubDivV%2BeUaSNnEmJpNr3enPzSopD2yVSDrq9FTdnPdfFjjT2QGTv3rdCOxZTPNLOeU4x&X-Amz-Signature=57b9d0de6120e824823bdacf3ab5af87df0451879b36e80fdf80571e16975463&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8099f22c7f11e502&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TRREV7K2%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T043051Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG5uwYPiEaaTIOT5CeP3fX9mFpW3AFrr0sa9WWpr%2FlA4AiEA6MEBmmFzKMovyHmgqRJn6objTfEL02sSWEhwtCKDzdQq%2FwMIfRAAGgw2Mzc0MjMxODM4MDUiDEd6NYTJrJMrF%2FG1NSrcA7hDG%2BQB72BZXLERAsBsW3gmoE8atvo9k3wpI2rE9sRNLL4iKyGXzvW8iY8inDZWvQdkv3rtlSk46%2Fwgr2TbE7%2Fhsx33IZL%2FnWzswlMrOUzEFvFmsN8M3mRWqyN5mrGHWIVY3Fred5zl7RE2iIQllQixKNj15undB96Y1k1pzzxmFA74wNvIGSBo%2BCxp4S1HdxuMXm2curLyDVUF2I35TxGfJ%2BFuKFpb0W31c0AOXhh3YdNNc%2BG36F7scwFqQpO8d%2F57ARKfwpUQfWBTNks3bov9%2BrH6BLuWMkQnS%2BR6%2BBrUFC5Q9%2B5xsdtoL4IRQQu%2By9tR4MiBx3tAnm0ferz%2FThGPMI9L7wZkuKx9mu6PMgd9ds70U7xV4E0Eqq78jQxQ3Kosq96xn1j0B2om3BgqW2HoIqeCZroMpC6TSQpze4fIkdYc%2FTayBfdKa9JsCHHMcBXqHvmLxWy8d8P2rNA9OTX5BwvV2T2L4LXZOJwdoXzbSpECsn2gGxQkzTHJBTlgkZziDg9WUi8Ji1k5eaRwOO1yYYIbq4DiW%2BJZsK%2BwWTQpJQqdIu4oEl5ZIMsBi6uIFPzL%2BnEan7cBK6NWyARkbihyjS%2BHbw5k4F7EiyJENpLCzvKXFz1vphoQczNKMP%2BBg9kGOqUBSw2ETU3DerZukBiUyY5oOXrZgw239nAL7M4uf56uuHCw0kkHsAzieAywSyfWkPDDr1wpOWhXyCwZp5JxB09F3uPizYQT4T5gAeMntOz5lPzqwWKInconDvTncziQCJgImdsGQcyuYZR7QkXNgvO3lB%2F9ubDivV%2BeUaSNnEmJpNr3enPzSopD2yVSDrq9FTdnPdfFjjT2QGTv3rdCOxZTPNLOeU4x&X-Amz-Signature=930ffd61f3a29228b74336478e4a53e82c7516b8b0a5cc79131b1ddf48b57284&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c69a8499e233406f&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TRREV7K2%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T043051Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG5uwYPiEaaTIOT5CeP3fX9mFpW3AFrr0sa9WWpr%2FlA4AiEA6MEBmmFzKMovyHmgqRJn6objTfEL02sSWEhwtCKDzdQq%2FwMIfRAAGgw2Mzc0MjMxODM4MDUiDEd6NYTJrJMrF%2FG1NSrcA7hDG%2BQB72BZXLERAsBsW3gmoE8atvo9k3wpI2rE9sRNLL4iKyGXzvW8iY8inDZWvQdkv3rtlSk46%2Fwgr2TbE7%2Fhsx33IZL%2FnWzswlMrOUzEFvFmsN8M3mRWqyN5mrGHWIVY3Fred5zl7RE2iIQllQixKNj15undB96Y1k1pzzxmFA74wNvIGSBo%2BCxp4S1HdxuMXm2curLyDVUF2I35TxGfJ%2BFuKFpb0W31c0AOXhh3YdNNc%2BG36F7scwFqQpO8d%2F57ARKfwpUQfWBTNks3bov9%2BrH6BLuWMkQnS%2BR6%2BBrUFC5Q9%2B5xsdtoL4IRQQu%2By9tR4MiBx3tAnm0ferz%2FThGPMI9L7wZkuKx9mu6PMgd9ds70U7xV4E0Eqq78jQxQ3Kosq96xn1j0B2om3BgqW2HoIqeCZroMpC6TSQpze4fIkdYc%2FTayBfdKa9JsCHHMcBXqHvmLxWy8d8P2rNA9OTX5BwvV2T2L4LXZOJwdoXzbSpECsn2gGxQkzTHJBTlgkZziDg9WUi8Ji1k5eaRwOO1yYYIbq4DiW%2BJZsK%2BwWTQpJQqdIu4oEl5ZIMsBi6uIFPzL%2BnEan7cBK6NWyARkbihyjS%2BHbw5k4F7EiyJENpLCzvKXFz1vphoQczNKMP%2BBg9kGOqUBSw2ETU3DerZukBiUyY5oOXrZgw239nAL7M4uf56uuHCw0kkHsAzieAywSyfWkPDDr1wpOWhXyCwZp5JxB09F3uPizYQT4T5gAeMntOz5lPzqwWKInconDvTncziQCJgImdsGQcyuYZR7QkXNgvO3lB%2F9ubDivV%2BeUaSNnEmJpNr3enPzSopD2yVSDrq9FTdnPdfFjjT2QGTv3rdCOxZTPNLOeU4x&X-Amz-Signature=8eb064b3e7c39c80d4ac6a3b7c20cd213c3864a9270c894b305071dc3c8f9bc9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cb8d49ff6716648e&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466334EWOR3%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T043051Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIB217F1UtyLTkXn%2FeUGuk2HIMjZzDv%2B9YYzZiiOBEUrtAiAuDyt2jZLM1YLuK9%2FSJ9WQ9%2B7JipxqPwGQUN%2Fx7p70eyr%2FAwh9EAAaDDYzNzQyMzE4MzgwNSIM4pZXJTF9CMqVydg7KtwDmtRfsVKu9%2B0vnBK3FodrKsc4K6qShoYG5mxoHyWSJ%2FwMZCVuV%2B6zjrNbdB9qYCUGBps%2BbrnWCBT64jz41QlzAOEWp9vQuHzaFJOPXsPZzjnVKs5sCTPEPoZ49QO7VQQJiputYwSnG7MiCx1SoRr%2FaedC5L3Y%2BtQMy0Ui77An0GHW%2FLb5xstSUuCq7Fa91wHVvDUR9kXLQOr0P0EoWIGp%2BrT5zmZ0MiLT4olH1FnwdEpH9UCjcuNYDG3k17v%2Fy5ji20k07SxXWn3gAtKR8xijnZgD06Np%2BiICwm7VvOGbj7DC3LR4VkRo2vAp6ybFKtGFyDdoehh70FMK0Y0D1eK6pmaIYrdnMDaSQpcZFwIbiZ4ijOKFekyUVVexxLyW%2BvUP%2FD6%2FcEdzGZFnrh%2FdHbLgEcoHa96OaOIYTkpP4ZY%2BS%2F6mHQre6F5y7YaIYorYEFckDdXBzZWlrfMsGM0P6FG%2FmTTkcAghIqt2yuT0bLRLPesFKcCLcaZiIUlaDN%2BFLL%2FBqrDvcJ8DJID2I7S5g5pn8GJUXpEhQSlFTtQu5RSewABCMjzOoHDVfCJUqV35X07WshECwJMptLvSj6rEMoRlryUANk08pUp7DQOwml56BL8JmYVJSUhSoBdQFhIwt4OD2QY6pgF47cSL9HRPmEIkAyNytD4zmQV1VyfF3hCKVTgrY6D2%2FUUYFo6n5GI1MP89sI2dZ3QMXpvrGsMy3cfyQPobc9AfwmFBLae3VZvajqU20smf3Ru%2FYLr7xTP6tPv5WQUtXziH%2BzpOHoBCok6r9dCLd8MOqWJTUSHjpuwRiLLge87Po0RE0FAqYxHIj13Nt0%2ByXN9CBmFvd%2F5sFVCvZ%2F9%2FltFYVllEKr%2B7&X-Amz-Signature=3771bc8b83d8de73742d845b6460212a9811d2a1d1f2425b0089ba8b8e7eba83&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e6a4a019b961a695&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466334EWOR3%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T043051Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIB217F1UtyLTkXn%2FeUGuk2HIMjZzDv%2B9YYzZiiOBEUrtAiAuDyt2jZLM1YLuK9%2FSJ9WQ9%2B7JipxqPwGQUN%2Fx7p70eyr%2FAwh9EAAaDDYzNzQyMzE4MzgwNSIM4pZXJTF9CMqVydg7KtwDmtRfsVKu9%2B0vnBK3FodrKsc4K6qShoYG5mxoHyWSJ%2FwMZCVuV%2B6zjrNbdB9qYCUGBps%2BbrnWCBT64jz41QlzAOEWp9vQuHzaFJOPXsPZzjnVKs5sCTPEPoZ49QO7VQQJiputYwSnG7MiCx1SoRr%2FaedC5L3Y%2BtQMy0Ui77An0GHW%2FLb5xstSUuCq7Fa91wHVvDUR9kXLQOr0P0EoWIGp%2BrT5zmZ0MiLT4olH1FnwdEpH9UCjcuNYDG3k17v%2Fy5ji20k07SxXWn3gAtKR8xijnZgD06Np%2BiICwm7VvOGbj7DC3LR4VkRo2vAp6ybFKtGFyDdoehh70FMK0Y0D1eK6pmaIYrdnMDaSQpcZFwIbiZ4ijOKFekyUVVexxLyW%2BvUP%2FD6%2FcEdzGZFnrh%2FdHbLgEcoHa96OaOIYTkpP4ZY%2BS%2F6mHQre6F5y7YaIYorYEFckDdXBzZWlrfMsGM0P6FG%2FmTTkcAghIqt2yuT0bLRLPesFKcCLcaZiIUlaDN%2BFLL%2FBqrDvcJ8DJID2I7S5g5pn8GJUXpEhQSlFTtQu5RSewABCMjzOoHDVfCJUqV35X07WshECwJMptLvSj6rEMoRlryUANk08pUp7DQOwml56BL8JmYVJSUhSoBdQFhIwt4OD2QY6pgF47cSL9HRPmEIkAyNytD4zmQV1VyfF3hCKVTgrY6D2%2FUUYFo6n5GI1MP89sI2dZ3QMXpvrGsMy3cfyQPobc9AfwmFBLae3VZvajqU20smf3Ru%2FYLr7xTP6tPv5WQUtXziH%2BzpOHoBCok6r9dCLd8MOqWJTUSHjpuwRiLLge87Po0RE0FAqYxHIj13Nt0%2ByXN9CBmFvd%2F5sFVCvZ%2F9%2FltFYVllEKr%2B7&X-Amz-Signature=44c822bd8a59ae0ac336f49573d963ba3a0aec3d9b5ecfd4a8fb34718eb6f783&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9fab73b0cbb103a2&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466334EWOR3%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T043051Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIB217F1UtyLTkXn%2FeUGuk2HIMjZzDv%2B9YYzZiiOBEUrtAiAuDyt2jZLM1YLuK9%2FSJ9WQ9%2B7JipxqPwGQUN%2Fx7p70eyr%2FAwh9EAAaDDYzNzQyMzE4MzgwNSIM4pZXJTF9CMqVydg7KtwDmtRfsVKu9%2B0vnBK3FodrKsc4K6qShoYG5mxoHyWSJ%2FwMZCVuV%2B6zjrNbdB9qYCUGBps%2BbrnWCBT64jz41QlzAOEWp9vQuHzaFJOPXsPZzjnVKs5sCTPEPoZ49QO7VQQJiputYwSnG7MiCx1SoRr%2FaedC5L3Y%2BtQMy0Ui77An0GHW%2FLb5xstSUuCq7Fa91wHVvDUR9kXLQOr0P0EoWIGp%2BrT5zmZ0MiLT4olH1FnwdEpH9UCjcuNYDG3k17v%2Fy5ji20k07SxXWn3gAtKR8xijnZgD06Np%2BiICwm7VvOGbj7DC3LR4VkRo2vAp6ybFKtGFyDdoehh70FMK0Y0D1eK6pmaIYrdnMDaSQpcZFwIbiZ4ijOKFekyUVVexxLyW%2BvUP%2FD6%2FcEdzGZFnrh%2FdHbLgEcoHa96OaOIYTkpP4ZY%2BS%2F6mHQre6F5y7YaIYorYEFckDdXBzZWlrfMsGM0P6FG%2FmTTkcAghIqt2yuT0bLRLPesFKcCLcaZiIUlaDN%2BFLL%2FBqrDvcJ8DJID2I7S5g5pn8GJUXpEhQSlFTtQu5RSewABCMjzOoHDVfCJUqV35X07WshECwJMptLvSj6rEMoRlryUANk08pUp7DQOwml56BL8JmYVJSUhSoBdQFhIwt4OD2QY6pgF47cSL9HRPmEIkAyNytD4zmQV1VyfF3hCKVTgrY6D2%2FUUYFo6n5GI1MP89sI2dZ3QMXpvrGsMy3cfyQPobc9AfwmFBLae3VZvajqU20smf3Ru%2FYLr7xTP6tPv5WQUtXziH%2BzpOHoBCok6r9dCLd8MOqWJTUSHjpuwRiLLge87Po0RE0FAqYxHIj13Nt0%2ByXN9CBmFvd%2F5sFVCvZ%2F9%2FltFYVllEKr%2B7&X-Amz-Signature=0ee70dffc784129fd4757244e93aa3dce7ace05890d56e1b50afb811a287f0ea&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1983d2aa205caefa&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466334EWOR3%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T043051Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIB217F1UtyLTkXn%2FeUGuk2HIMjZzDv%2B9YYzZiiOBEUrtAiAuDyt2jZLM1YLuK9%2FSJ9WQ9%2B7JipxqPwGQUN%2Fx7p70eyr%2FAwh9EAAaDDYzNzQyMzE4MzgwNSIM4pZXJTF9CMqVydg7KtwDmtRfsVKu9%2B0vnBK3FodrKsc4K6qShoYG5mxoHyWSJ%2FwMZCVuV%2B6zjrNbdB9qYCUGBps%2BbrnWCBT64jz41QlzAOEWp9vQuHzaFJOPXsPZzjnVKs5sCTPEPoZ49QO7VQQJiputYwSnG7MiCx1SoRr%2FaedC5L3Y%2BtQMy0Ui77An0GHW%2FLb5xstSUuCq7Fa91wHVvDUR9kXLQOr0P0EoWIGp%2BrT5zmZ0MiLT4olH1FnwdEpH9UCjcuNYDG3k17v%2Fy5ji20k07SxXWn3gAtKR8xijnZgD06Np%2BiICwm7VvOGbj7DC3LR4VkRo2vAp6ybFKtGFyDdoehh70FMK0Y0D1eK6pmaIYrdnMDaSQpcZFwIbiZ4ijOKFekyUVVexxLyW%2BvUP%2FD6%2FcEdzGZFnrh%2FdHbLgEcoHa96OaOIYTkpP4ZY%2BS%2F6mHQre6F5y7YaIYorYEFckDdXBzZWlrfMsGM0P6FG%2FmTTkcAghIqt2yuT0bLRLPesFKcCLcaZiIUlaDN%2BFLL%2FBqrDvcJ8DJID2I7S5g5pn8GJUXpEhQSlFTtQu5RSewABCMjzOoHDVfCJUqV35X07WshECwJMptLvSj6rEMoRlryUANk08pUp7DQOwml56BL8JmYVJSUhSoBdQFhIwt4OD2QY6pgF47cSL9HRPmEIkAyNytD4zmQV1VyfF3hCKVTgrY6D2%2FUUYFo6n5GI1MP89sI2dZ3QMXpvrGsMy3cfyQPobc9AfwmFBLae3VZvajqU20smf3Ru%2FYLr7xTP6tPv5WQUtXziH%2BzpOHoBCok6r9dCLd8MOqWJTUSHjpuwRiLLge87Po0RE0FAqYxHIj13Nt0%2ByXN9CBmFvd%2F5sFVCvZ%2F9%2FltFYVllEKr%2B7&X-Amz-Signature=738233db8f75bc5fac27518e8fc5df13c65401079c1ead591ba5c33b1cacb9ec&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3d006481df1f8c03&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SZLDSDO3%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T043052Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCLFd4CYV43dmWqJD7xEnIwfCiRPm%2B8eVXTMr8kAyAPBgIgFajMq2Csg5ErF6sdjrm5S%2BHpT%2FwKc0atMzwl2kKf%2Bw0q%2FwMIfRAAGgw2Mzc0MjMxODM4MDUiDB7OzPSoavczw6eXjyrcA9mg1u8zPPcOIoNxjZ073%2F31xTnugUXywYIag0fycwGD72IhCqzbAXmuJyeN9vMP2A1yrETcSmwUcLDrvJlNQoo0%2Fmg6ybvpgtAH%2FN416LZw0MRn32neMgtV28EEJUbASiaN0NdpWaQ1gdsUF2IzU9EnwYWQtDYqeYfSlIFher7s4L7a07TCh9DuQ%2B%2BTR8jF798OnFCYGqnjq0fmPrjhJkAkCQPSzH0YH3irPCXi4qSZWDZE1ojLNCDsVaB96LjMOzY2fs4quTDtm1GG%2B6h3VDekUi%2BJ1EYjuQa6SYSMpucYDENW2j3qojz%2BDcjlAm0Su2nugaQvAFV6v64O2H4JW9EmN9A6txyRsOFKRva4hi5%2B29KEOKIe%2BKBb30laDdPTDErnzQRg%2Fdrf3Fx%2BDYQfZpODZZbuTGpj9xW6II%2FSkrXNXW25TE6siDtIRzc3Lm%2FVQQc560y2gHHEDCgIJdYrawBLoI2YbZGWqaRJwekqUTmjDQV2g%2FSw3GmohKMnhkZDa4OeWMCyIfn1luUbSE09XT3O1BjbOGg8Z2kav1hto%2BSFs4pQo7ZcE%2FXhvDd%2BmYgQJITKHh%2FbH0kpcC3hVO6jmUp%2BsG96wEvic81D6kxyh9DoswaHamcWtflvFKb5MJ%2BBg9kGOqUBaxzX9aZNCAXqnUTz4OSllT8rWNojrC06n0fieo7aUwpIayFJLgya5WUfUdN4MeUa%2Bf4f%2FmjlBtmVQ5TekLhZBO2TVIQ6VBSErac%2FIMSfS%2FrOvwWs6yg5SacuyyFiYcg%2Be0sPwGM0ZIdqPTvnVTJfQ3KJ1gULy6TQ9ev2u5JS%2B63pv%2B4NG9d8aMJwa3t0%2B%2Fh9%2Fk8NbsxLBT2iMenAHr%2FwEIJGnWvC&X-Amz-Signature=8c341d58a4cafb10d71eeb6fa2755b58059cee968562e0424c179d67ce8ca8dd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a806a9d43d7d01c1&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VNFUJLML%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T043052Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD41nrOV7ILb%2BviLKUVkAf5iVQ%2F2zrfKktcH%2F0amgpGSwIhAKhVFiVZpYfxFqpfJvtz55J6MdxoTDL%2F0yUgiV%2FAhxY7Kv8DCH0QABoMNjM3NDIzMTgzODA1Igy5G6JuJsWWbnoVnQIq3AOnuVR70Dwlzas29ckFvoRtqg0hyp67g5qbzSMfSQOengEHL3lFnJMdXj55ydADodvxI1lXzgl0X1fZd32wkoLjBim0PUNFsbq1q0gDc8504gQ3ej235Pgj9GVWAcqDHYxlE0fCE7mxdIpctJJzuGLDOyE7EXH5pRLkEO%2Ff2CzeWECrYr8CJpUxbgAD8xWGv5wtxYmTnuZqhA4KszEJ7ZlZNEiC71Tt3%2FRG13%2BY%2FrmX84pIZTvJlQdSpw5g480lF7QFwm6OhXJOu8A1c%2F44B7J%2BiMdHOZZkloden%2BwTtzLnmkbosngbzlJfh%2FUCVWznB0Q7vAIJd5Gazp%2BBE5nWcRqpCQlLyfEDgZ1uLsO0HFfDpw9w6SQ0vjcwzpfJCkppGODAMmUo2xUac08LxWkd%2FuKJibKYXPU4sYMwNL65WDih%2FGfNOU1v5YPMbAeRYzXurS9BkBBfBiA7Tv3IPkH54RB255d1j2v%2F8J1ejkGwbvVhoCd%2FMyLTklNGDXhT5YRBzIUPrDZLLndxxdVWMnUFTnox%2BdY0a7nSZkrqtRkYT5Ono9CwF7PeWD%2Bg6F24PEjdtPfXwn0f7Xm10Yrxi28BWtFt0WWGmAu1KbKIghyzTcquEwcPoh43LYoGgKmngDC1gYPZBjqkAYo7v1dT8WbnuTGqI5vbAqQbPYIEjPOlnLOEg6SwbBDQU43kGwPKZIhkk6QZXybpo54dOYPvSS2Dipz%2BtJ%2BS2fE6KYvBytYZNMKnsTifqYVt9BPdMeQmfmhBJaUrlpF3I3sn2lu%2F%2FLZerzlgii00Fer%2Blzx7ysSAP%2BV7275X1UNFTCWDA2%2FYsvWl7VenazcdLmuHLp%2FLm7y7cTGxwngpRsLOQSn8&X-Amz-Signature=ebde2cf6c5ae2fa4f2fc2deecf33edfba9d715b4d5f315aba4dfb8ce856279a3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f934bb556f0262f9&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VNFUJLML%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T043052Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD41nrOV7ILb%2BviLKUVkAf5iVQ%2F2zrfKktcH%2F0amgpGSwIhAKhVFiVZpYfxFqpfJvtz55J6MdxoTDL%2F0yUgiV%2FAhxY7Kv8DCH0QABoMNjM3NDIzMTgzODA1Igy5G6JuJsWWbnoVnQIq3AOnuVR70Dwlzas29ckFvoRtqg0hyp67g5qbzSMfSQOengEHL3lFnJMdXj55ydADodvxI1lXzgl0X1fZd32wkoLjBim0PUNFsbq1q0gDc8504gQ3ej235Pgj9GVWAcqDHYxlE0fCE7mxdIpctJJzuGLDOyE7EXH5pRLkEO%2Ff2CzeWECrYr8CJpUxbgAD8xWGv5wtxYmTnuZqhA4KszEJ7ZlZNEiC71Tt3%2FRG13%2BY%2FrmX84pIZTvJlQdSpw5g480lF7QFwm6OhXJOu8A1c%2F44B7J%2BiMdHOZZkloden%2BwTtzLnmkbosngbzlJfh%2FUCVWznB0Q7vAIJd5Gazp%2BBE5nWcRqpCQlLyfEDgZ1uLsO0HFfDpw9w6SQ0vjcwzpfJCkppGODAMmUo2xUac08LxWkd%2FuKJibKYXPU4sYMwNL65WDih%2FGfNOU1v5YPMbAeRYzXurS9BkBBfBiA7Tv3IPkH54RB255d1j2v%2F8J1ejkGwbvVhoCd%2FMyLTklNGDXhT5YRBzIUPrDZLLndxxdVWMnUFTnox%2BdY0a7nSZkrqtRkYT5Ono9CwF7PeWD%2Bg6F24PEjdtPfXwn0f7Xm10Yrxi28BWtFt0WWGmAu1KbKIghyzTcquEwcPoh43LYoGgKmngDC1gYPZBjqkAYo7v1dT8WbnuTGqI5vbAqQbPYIEjPOlnLOEg6SwbBDQU43kGwPKZIhkk6QZXybpo54dOYPvSS2Dipz%2BtJ%2BS2fE6KYvBytYZNMKnsTifqYVt9BPdMeQmfmhBJaUrlpF3I3sn2lu%2F%2FLZerzlgii00Fer%2Blzx7ysSAP%2BV7275X1UNFTCWDA2%2FYsvWl7VenazcdLmuHLp%2FLm7y7cTGxwngpRsLOQSn8&X-Amz-Signature=08ec082f6e46ce4a90f8704969935b041774cab09aa8e286c5857125ffca9131&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a11050f8a5aa5580&x-notion-source=api)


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
