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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665RPJ5GZJ%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T144112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAYaCXVzLXdlc3QtMiJIMEYCIQCaHbkrSRCtIVXetX0XhvXYz%2BCytPqcLhPqojXmk%2FDrhAIhAJsGZSM4PQwdqep0UR0RP2Qmu2ITFHQ%2Fu1%2B3irLM6Qb%2FKogECM7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxVfKpQXLccys14I5Uq3AOyC4M3eTT85iduBv805BL2D6qrcOYGrZv9oPdCmnkscP5S5h4vuq%2Bfr9VNijcHJZ%2BGvJB%2BShwMkfHiCVhAJi66iTrVQxlVkQmKu5b02DC3RSFzi3GBtpIQermLUJQqgDZhXk0T3%2BkW3Y397Zzs5YKiMPy8qlOWFxi8x4XP2OhbpdVOpRzbs2jN%2FF7IYB947YnzBoBSj1DA5zH9WxL2KSWXFBZ5ubghFP2ulX5LQsSkgrEefGrk%2BN1hCfZ0O6gLCVSAPJ7cy1nA2t6uXolZ3eaFq3zXstHttL8W6mz7WvH4KoNuZZgkxFQ6Pgdm0tg%2B6Mn7GhtvAGntkQ3s8EcbBTwwfnfKpqpaNugXmORQ%2FuoELxHtOQ4%2FGHA5iJlpBm1zrGlmNHQ877BvIbF9G7j9jj%2BfY%2BfkfmyPjrCFTNiJT4%2BVUCJrMALogZ3WEg%2FwV%2BUMeKeRT78P63Y%2BbBCpqwCxADn6ljcae2O1%2FMQRrmVULqQKH0E8xAjCgP252bi8xOm0JezR9E0%2FfujXQswkUkdFcPre0bP1LNeoL4ZC1EmF7P9cOrD%2BNv1Ki2vyP9HTs%2FzwFXgvY31bRyPzImoaRoApw2kzUMvm0v24Yfp5sgxjocViBpo02kyb1GUPm6%2BW3TDq5ZTZBjqkASyTvorRjX6hU7DIaR7BR39S9an2qIGCoYqiKd3z7NgG0KUCrRjfWsBM0NO7oR5KkbzKHUqeo4FPc1sqnRZjAinVuBChdOUSajpjFZe3qv0YAzVPyUEljgEdoGNPF8D258TCHGhl5t0U4qW2a3CgMYErv3umFBaBpXCF%2FfuXYmytZ%2BUmEZf2cKDviLVgjQlGPCJ4BrnMCKVeCd6fBbVeh4k0kyCn&X-Amz-Signature=76a85bad610a00f6039b76be3d948816b410308e99b46f46650f2cb449f42d68&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c72bbd68376aaa31&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665RPJ5GZJ%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T144112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAYaCXVzLXdlc3QtMiJIMEYCIQCaHbkrSRCtIVXetX0XhvXYz%2BCytPqcLhPqojXmk%2FDrhAIhAJsGZSM4PQwdqep0UR0RP2Qmu2ITFHQ%2Fu1%2B3irLM6Qb%2FKogECM7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxVfKpQXLccys14I5Uq3AOyC4M3eTT85iduBv805BL2D6qrcOYGrZv9oPdCmnkscP5S5h4vuq%2Bfr9VNijcHJZ%2BGvJB%2BShwMkfHiCVhAJi66iTrVQxlVkQmKu5b02DC3RSFzi3GBtpIQermLUJQqgDZhXk0T3%2BkW3Y397Zzs5YKiMPy8qlOWFxi8x4XP2OhbpdVOpRzbs2jN%2FF7IYB947YnzBoBSj1DA5zH9WxL2KSWXFBZ5ubghFP2ulX5LQsSkgrEefGrk%2BN1hCfZ0O6gLCVSAPJ7cy1nA2t6uXolZ3eaFq3zXstHttL8W6mz7WvH4KoNuZZgkxFQ6Pgdm0tg%2B6Mn7GhtvAGntkQ3s8EcbBTwwfnfKpqpaNugXmORQ%2FuoELxHtOQ4%2FGHA5iJlpBm1zrGlmNHQ877BvIbF9G7j9jj%2BfY%2BfkfmyPjrCFTNiJT4%2BVUCJrMALogZ3WEg%2FwV%2BUMeKeRT78P63Y%2BbBCpqwCxADn6ljcae2O1%2FMQRrmVULqQKH0E8xAjCgP252bi8xOm0JezR9E0%2FfujXQswkUkdFcPre0bP1LNeoL4ZC1EmF7P9cOrD%2BNv1Ki2vyP9HTs%2FzwFXgvY31bRyPzImoaRoApw2kzUMvm0v24Yfp5sgxjocViBpo02kyb1GUPm6%2BW3TDq5ZTZBjqkASyTvorRjX6hU7DIaR7BR39S9an2qIGCoYqiKd3z7NgG0KUCrRjfWsBM0NO7oR5KkbzKHUqeo4FPc1sqnRZjAinVuBChdOUSajpjFZe3qv0YAzVPyUEljgEdoGNPF8D258TCHGhl5t0U4qW2a3CgMYErv3umFBaBpXCF%2FfuXYmytZ%2BUmEZf2cKDviLVgjQlGPCJ4BrnMCKVeCd6fBbVeh4k0kyCn&X-Amz-Signature=12b4ec37c171e7338945b878fdc5798c7c21f90703dffcc67fa7be905ef3b7fc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=22b547c82d2150b7&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665RPJ5GZJ%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T144112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAYaCXVzLXdlc3QtMiJIMEYCIQCaHbkrSRCtIVXetX0XhvXYz%2BCytPqcLhPqojXmk%2FDrhAIhAJsGZSM4PQwdqep0UR0RP2Qmu2ITFHQ%2Fu1%2B3irLM6Qb%2FKogECM7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxVfKpQXLccys14I5Uq3AOyC4M3eTT85iduBv805BL2D6qrcOYGrZv9oPdCmnkscP5S5h4vuq%2Bfr9VNijcHJZ%2BGvJB%2BShwMkfHiCVhAJi66iTrVQxlVkQmKu5b02DC3RSFzi3GBtpIQermLUJQqgDZhXk0T3%2BkW3Y397Zzs5YKiMPy8qlOWFxi8x4XP2OhbpdVOpRzbs2jN%2FF7IYB947YnzBoBSj1DA5zH9WxL2KSWXFBZ5ubghFP2ulX5LQsSkgrEefGrk%2BN1hCfZ0O6gLCVSAPJ7cy1nA2t6uXolZ3eaFq3zXstHttL8W6mz7WvH4KoNuZZgkxFQ6Pgdm0tg%2B6Mn7GhtvAGntkQ3s8EcbBTwwfnfKpqpaNugXmORQ%2FuoELxHtOQ4%2FGHA5iJlpBm1zrGlmNHQ877BvIbF9G7j9jj%2BfY%2BfkfmyPjrCFTNiJT4%2BVUCJrMALogZ3WEg%2FwV%2BUMeKeRT78P63Y%2BbBCpqwCxADn6ljcae2O1%2FMQRrmVULqQKH0E8xAjCgP252bi8xOm0JezR9E0%2FfujXQswkUkdFcPre0bP1LNeoL4ZC1EmF7P9cOrD%2BNv1Ki2vyP9HTs%2FzwFXgvY31bRyPzImoaRoApw2kzUMvm0v24Yfp5sgxjocViBpo02kyb1GUPm6%2BW3TDq5ZTZBjqkASyTvorRjX6hU7DIaR7BR39S9an2qIGCoYqiKd3z7NgG0KUCrRjfWsBM0NO7oR5KkbzKHUqeo4FPc1sqnRZjAinVuBChdOUSajpjFZe3qv0YAzVPyUEljgEdoGNPF8D258TCHGhl5t0U4qW2a3CgMYErv3umFBaBpXCF%2FfuXYmytZ%2BUmEZf2cKDviLVgjQlGPCJ4BrnMCKVeCd6fBbVeh4k0kyCn&X-Amz-Signature=db0f109a87ccb2d16c1c74f1701dde95ee29044297d6bfdc21ad0157f95afd9b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6598541a6d4265b9&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UIUNCOYD%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T144112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJHMEUCIG%2FXnLtQMO7dfvioe6J5%2BibjwjrwaC1vAecyocLOU8H1AiEAh1n1BhDe5WZx2%2FLACHu5VKAPn3E5%2BXluOh91eWx2UugqiAQIzv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMpiNWI%2BlWeaJ9XC8SrcAyAJbYl%2BtB6gAFJloRBBJDpu1qW76yEf5jHOBPHH%2FpkLOYtc5mErdVnzOKuTX4Rrrt%2BdF9FzUdVA%2FluLxhbtq%2FXMPiIiKsrYLiSvuVgTtvp%2Fs5w4RqSqrc53EZSN88EpxoMbSyjSzHtxzkRUiH6%2FbKF%2FV9XsvUp%2BkB2kW13zEDsz1v9BIv7vbQ075pNfE7FvzAJSrnqOaKE2gwaRcTjj9J6MSRvAS3dgElgMtV%2F5hoaYTzmXjogHNdndL98Ix5VG91O8JoqMn%2FSDLeuNuEBIE7PbM3vvkISnCMi9ip2KdKHIde1QJL%2FIig6LVqsyzKiaMvSTKYxHjYiOfc9EBw7v%2BBn7LsBtK0niiqvwlRJOzYfPEFWqXDV9Flq70173OV3D0xrqWmprWXWJ3XzCLo0xRru1DRqDsfYjlirvQYyaliE%2BeF%2Bf70m3ydWD6HfLKZrcrzoYrMDSyEhhRRB08uKxIA709YMEGzOrIYsJ%2Fadc198HokEvjqRsmTKLkO78yihZH7YM4IFEzmdb2uMkWyre74K6DZmvmzBJlTfxlS9f30lNm2YDcYrIjqYtAeeVRLCjC8CSqIX%2B7a4yFKTS0jMVTvoneVTmN%2BqrHNl4IxyZZNOtYKimo%2BET%2FW360WZ%2FMPfilNkGOqUBulPL7lqBU7rtDbdx2uD88POmx6rma55UAVzo1nk%2BRMRs65LFEf4RugQJQxF1MDnZh%2BEueKttmsAeP6aflaC%2F3tkW0ezm2WRWNV5BKAWaQJZVVU3e%2F3hrP06YAHUhXbW3eABzFzRv1IBs2UZWBPZ9B3rKLvLuYFlfXQm99E1qes727f7h%2F3JgDb%2F4tWplbM1D%2Behbxqe%2BfYm%2BR3zs7G5iStHwLmzT&X-Amz-Signature=f60eaf23ff6ba2cde6d2ca0b25104f30a3a4299d77fbffc91765375189f16364&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ddbeacf2e1098c5d&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UIUNCOYD%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T144112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJHMEUCIG%2FXnLtQMO7dfvioe6J5%2BibjwjrwaC1vAecyocLOU8H1AiEAh1n1BhDe5WZx2%2FLACHu5VKAPn3E5%2BXluOh91eWx2UugqiAQIzv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMpiNWI%2BlWeaJ9XC8SrcAyAJbYl%2BtB6gAFJloRBBJDpu1qW76yEf5jHOBPHH%2FpkLOYtc5mErdVnzOKuTX4Rrrt%2BdF9FzUdVA%2FluLxhbtq%2FXMPiIiKsrYLiSvuVgTtvp%2Fs5w4RqSqrc53EZSN88EpxoMbSyjSzHtxzkRUiH6%2FbKF%2FV9XsvUp%2BkB2kW13zEDsz1v9BIv7vbQ075pNfE7FvzAJSrnqOaKE2gwaRcTjj9J6MSRvAS3dgElgMtV%2F5hoaYTzmXjogHNdndL98Ix5VG91O8JoqMn%2FSDLeuNuEBIE7PbM3vvkISnCMi9ip2KdKHIde1QJL%2FIig6LVqsyzKiaMvSTKYxHjYiOfc9EBw7v%2BBn7LsBtK0niiqvwlRJOzYfPEFWqXDV9Flq70173OV3D0xrqWmprWXWJ3XzCLo0xRru1DRqDsfYjlirvQYyaliE%2BeF%2Bf70m3ydWD6HfLKZrcrzoYrMDSyEhhRRB08uKxIA709YMEGzOrIYsJ%2Fadc198HokEvjqRsmTKLkO78yihZH7YM4IFEzmdb2uMkWyre74K6DZmvmzBJlTfxlS9f30lNm2YDcYrIjqYtAeeVRLCjC8CSqIX%2B7a4yFKTS0jMVTvoneVTmN%2BqrHNl4IxyZZNOtYKimo%2BET%2FW360WZ%2FMPfilNkGOqUBulPL7lqBU7rtDbdx2uD88POmx6rma55UAVzo1nk%2BRMRs65LFEf4RugQJQxF1MDnZh%2BEueKttmsAeP6aflaC%2F3tkW0ezm2WRWNV5BKAWaQJZVVU3e%2F3hrP06YAHUhXbW3eABzFzRv1IBs2UZWBPZ9B3rKLvLuYFlfXQm99E1qes727f7h%2F3JgDb%2F4tWplbM1D%2Behbxqe%2BfYm%2BR3zs7G5iStHwLmzT&X-Amz-Signature=10d72c4a7437ecd2d2609b8aa8d69b5c7a44e972f8c758a341e6705b23bbfb26&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2d03d1447ae752e5&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UIUNCOYD%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T144112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJHMEUCIG%2FXnLtQMO7dfvioe6J5%2BibjwjrwaC1vAecyocLOU8H1AiEAh1n1BhDe5WZx2%2FLACHu5VKAPn3E5%2BXluOh91eWx2UugqiAQIzv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMpiNWI%2BlWeaJ9XC8SrcAyAJbYl%2BtB6gAFJloRBBJDpu1qW76yEf5jHOBPHH%2FpkLOYtc5mErdVnzOKuTX4Rrrt%2BdF9FzUdVA%2FluLxhbtq%2FXMPiIiKsrYLiSvuVgTtvp%2Fs5w4RqSqrc53EZSN88EpxoMbSyjSzHtxzkRUiH6%2FbKF%2FV9XsvUp%2BkB2kW13zEDsz1v9BIv7vbQ075pNfE7FvzAJSrnqOaKE2gwaRcTjj9J6MSRvAS3dgElgMtV%2F5hoaYTzmXjogHNdndL98Ix5VG91O8JoqMn%2FSDLeuNuEBIE7PbM3vvkISnCMi9ip2KdKHIde1QJL%2FIig6LVqsyzKiaMvSTKYxHjYiOfc9EBw7v%2BBn7LsBtK0niiqvwlRJOzYfPEFWqXDV9Flq70173OV3D0xrqWmprWXWJ3XzCLo0xRru1DRqDsfYjlirvQYyaliE%2BeF%2Bf70m3ydWD6HfLKZrcrzoYrMDSyEhhRRB08uKxIA709YMEGzOrIYsJ%2Fadc198HokEvjqRsmTKLkO78yihZH7YM4IFEzmdb2uMkWyre74K6DZmvmzBJlTfxlS9f30lNm2YDcYrIjqYtAeeVRLCjC8CSqIX%2B7a4yFKTS0jMVTvoneVTmN%2BqrHNl4IxyZZNOtYKimo%2BET%2FW360WZ%2FMPfilNkGOqUBulPL7lqBU7rtDbdx2uD88POmx6rma55UAVzo1nk%2BRMRs65LFEf4RugQJQxF1MDnZh%2BEueKttmsAeP6aflaC%2F3tkW0ezm2WRWNV5BKAWaQJZVVU3e%2F3hrP06YAHUhXbW3eABzFzRv1IBs2UZWBPZ9B3rKLvLuYFlfXQm99E1qes727f7h%2F3JgDb%2F4tWplbM1D%2Behbxqe%2BfYm%2BR3zs7G5iStHwLmzT&X-Amz-Signature=0ac0fdef6fe1139f65494f5ffaf941db25a0a1c520ff48cf4149f8fac44363ae&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9adb502a8ff9386b&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UIUNCOYD%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T144112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJHMEUCIG%2FXnLtQMO7dfvioe6J5%2BibjwjrwaC1vAecyocLOU8H1AiEAh1n1BhDe5WZx2%2FLACHu5VKAPn3E5%2BXluOh91eWx2UugqiAQIzv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMpiNWI%2BlWeaJ9XC8SrcAyAJbYl%2BtB6gAFJloRBBJDpu1qW76yEf5jHOBPHH%2FpkLOYtc5mErdVnzOKuTX4Rrrt%2BdF9FzUdVA%2FluLxhbtq%2FXMPiIiKsrYLiSvuVgTtvp%2Fs5w4RqSqrc53EZSN88EpxoMbSyjSzHtxzkRUiH6%2FbKF%2FV9XsvUp%2BkB2kW13zEDsz1v9BIv7vbQ075pNfE7FvzAJSrnqOaKE2gwaRcTjj9J6MSRvAS3dgElgMtV%2F5hoaYTzmXjogHNdndL98Ix5VG91O8JoqMn%2FSDLeuNuEBIE7PbM3vvkISnCMi9ip2KdKHIde1QJL%2FIig6LVqsyzKiaMvSTKYxHjYiOfc9EBw7v%2BBn7LsBtK0niiqvwlRJOzYfPEFWqXDV9Flq70173OV3D0xrqWmprWXWJ3XzCLo0xRru1DRqDsfYjlirvQYyaliE%2BeF%2Bf70m3ydWD6HfLKZrcrzoYrMDSyEhhRRB08uKxIA709YMEGzOrIYsJ%2Fadc198HokEvjqRsmTKLkO78yihZH7YM4IFEzmdb2uMkWyre74K6DZmvmzBJlTfxlS9f30lNm2YDcYrIjqYtAeeVRLCjC8CSqIX%2B7a4yFKTS0jMVTvoneVTmN%2BqrHNl4IxyZZNOtYKimo%2BET%2FW360WZ%2FMPfilNkGOqUBulPL7lqBU7rtDbdx2uD88POmx6rma55UAVzo1nk%2BRMRs65LFEf4RugQJQxF1MDnZh%2BEueKttmsAeP6aflaC%2F3tkW0ezm2WRWNV5BKAWaQJZVVU3e%2F3hrP06YAHUhXbW3eABzFzRv1IBs2UZWBPZ9B3rKLvLuYFlfXQm99E1qes727f7h%2F3JgDb%2F4tWplbM1D%2Behbxqe%2BfYm%2BR3zs7G5iStHwLmzT&X-Amz-Signature=57a1484dffd775ede1f7d5cdf68181919630dd367290db24ff054b213cece449&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6025f91ecda4b60b&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RZMCY6LF%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T144112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAYaCXVzLXdlc3QtMiJIMEYCIQCRLsBdw9%2Bwv7UgkIMgJSrV9dQeto3zcXVuBbF4jntGfwIhAJg%2FZPfmc5McBWUkZAYVY9hj837gOi%2FoQvMA3v31TCT9KogECM7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxgXCjmnUB7awk1LfUq3AMcOtRFk39Eu6YHaLO5jXgx0MFl5xQvutfchslnMvX1a0QYvHO2sPONkQkfXyBu81v%2BDx2dYD5fjcX%2FhJ5wwBBtRjYpAY3Udg8uXA75hLsqnoeygHKxQi2THgRsirOrFjuSQRWjRF%2FpVwWPiWmG%2FVqhzP2LjzQPwqmdKVwthKsyvGEK%2FW7obyv2fzbkc45d40%2BACbluGlmO5BOmips4TV%2Bk59vJ4Ii%2F%2FNsM%2FZBY8YLxhrXbCDw1UnAUg35q%2Fvgu%2BDYX62Pzc15fpkS1VvxtuafNQM0CIDWYJVk45nPJNELsx2dOuXoGG9yXVwv3vI4Cii5C563GkH8vTbWobEB257R%2BLRvfFTuP18FlXsQPwdc5Fm%2BQbta4Tz3xOU9ekpgpDzUzESxeNTOB1DlAGBApslrsvaHWAZddoOfo2jtkq4q6cbxHy1rf%2B41jDxqp18oKUSeMPES3hTZAxfNbA523%2FrWW3x2LgyzJrklBKbhQrjzbpzSHJ1zWqUCS0RvLdVRfky2qPCHVjzfgguh%2BSp0DXzoxMnL9QSGP7yoGYGkw5tDljJF4%2BlzLSOr%2BKu6W6n09pjpgrehionUfj8xmBWwiabrA1CjkR3OCGTUYXYnVJ%2F9cn0W2eIksmGRjO3tFiDDQ5ZTZBjqkAUZsTOXTCha5KPoBtg70T8MYZvUjdyHLopatcxmpuFRu6V1KY1S1u0IyHv%2Bs0TUx1n4G%2F70BxqqMO9AoSTzCGFZZqsY7%2FOVhzOMRVzclwtuXT6eAg0wSCDhkVCLsp6ayXnX1xyC%2Fhba6%2BsAW%2BmF6wf%2FPRCLYlKgKxc6%2B1nUoISxyJbi%2BcxjHDtXBlAChUQV1vn8kMwjpijvPYEeHQuPYRSOALrUR&X-Amz-Signature=b57485d099cfe1019324be198a2353c212f848a6b63a42f68832afd944b5ca90&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ca21440510f068aa&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666QLCONRQ%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T144112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJGMEQCIHBSy1BRxqfKybQVvqLFr422NeqLtXldQYcva93zM9gwAiAPO5rSjKp4cHdy%2BtILP0RDsn5qGhSck1%2Bd%2BqTg9MK4tCqIBAjO%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMmPlhWUEVyVoVaFOaKtwD8FeJn3ajjmmP6gUkRG9rj9k2THPu5LggR8Jh07hf6DYT7rxA681v20AYaDknvF1QGYbDueOeOl8D3CdBY31dTBvGkyCNXMp%2FpVg3JWlB3PCxLlu42%2BBPY6TZwmPncSuU15%2FS%2B%2B2bTuVJFqJ2H3CD2cNz484QVPSdlHbLc1wk7fI1pgG81clnSEJA34QMij66DxaMxf7Xn3TKdUidbw5dpkVBasCN7k4f5xpiuu240Zzi%2BTFHt2CSaxfCue%2BDANETDlwmPK9OajaZNFuMhSJR0QMySYId5YwhHqJQ49Q0vdTo%2FpS4Zd79fj6skYD%2Bcm4FJlmcp84Kg4wjGLHooPBGai%2FE4lb%2FSLxAj5QDbVhLSoomH0%2FOBeumqxgU450tcdPHvsh1cp90390Q3YftqGRoAUJ5L1Kya%2F%2FsojvOHGfaQcPxupoqmyxeur%2BIKSTRmHSO0O1A5h9%2BkLMu1JLUjYXaR%2Fk7ePqffeeoP25S0No3naFyQl5JQ8SJz78FYSHTblOKHn8K%2F9fkUZ7LCG0FnOzfQlybltmzAdkFVyq9cAQqbz5fXv9uEJWjMtZGM2gXeumqGzuG6QjUSPJPOvFc%2BbXuE76tbmgThksMGkiCgzQ9PwkCzpIhtyasa%2F9kupMwj%2BOU2QY6pgHQEaDm7Tpjpdm%2Fjxch%2BUuGVjFOkcgCUfZNNMprvwYXL%2B4JQO09ozd81%2BpBR61u4qVdjsyNMJWC7bK%2BvYU6x5zUYASwFzykDUMwNLewhBKx1ike9Azqy7hZ%2BJjT2oJAehz6QabAMZqN4JefFwPJJM6jyBi%2Bbx1%2B2i8kilw6g4Iic9sUGf74IxXvGS%2BxFYNfPU%2FV125eLTIgw71nvp2%2BNdnICsq%2BHK%2B4&X-Amz-Signature=deff5d42bf6348edd8f1ad7dc22cc065dc5505ca623f5cc7b58e2162f8eb4bde&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0fef66a7138b34c2&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666QLCONRQ%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T144112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJGMEQCIHBSy1BRxqfKybQVvqLFr422NeqLtXldQYcva93zM9gwAiAPO5rSjKp4cHdy%2BtILP0RDsn5qGhSck1%2Bd%2BqTg9MK4tCqIBAjO%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMmPlhWUEVyVoVaFOaKtwD8FeJn3ajjmmP6gUkRG9rj9k2THPu5LggR8Jh07hf6DYT7rxA681v20AYaDknvF1QGYbDueOeOl8D3CdBY31dTBvGkyCNXMp%2FpVg3JWlB3PCxLlu42%2BBPY6TZwmPncSuU15%2FS%2B%2B2bTuVJFqJ2H3CD2cNz484QVPSdlHbLc1wk7fI1pgG81clnSEJA34QMij66DxaMxf7Xn3TKdUidbw5dpkVBasCN7k4f5xpiuu240Zzi%2BTFHt2CSaxfCue%2BDANETDlwmPK9OajaZNFuMhSJR0QMySYId5YwhHqJQ49Q0vdTo%2FpS4Zd79fj6skYD%2Bcm4FJlmcp84Kg4wjGLHooPBGai%2FE4lb%2FSLxAj5QDbVhLSoomH0%2FOBeumqxgU450tcdPHvsh1cp90390Q3YftqGRoAUJ5L1Kya%2F%2FsojvOHGfaQcPxupoqmyxeur%2BIKSTRmHSO0O1A5h9%2BkLMu1JLUjYXaR%2Fk7ePqffeeoP25S0No3naFyQl5JQ8SJz78FYSHTblOKHn8K%2F9fkUZ7LCG0FnOzfQlybltmzAdkFVyq9cAQqbz5fXv9uEJWjMtZGM2gXeumqGzuG6QjUSPJPOvFc%2BbXuE76tbmgThksMGkiCgzQ9PwkCzpIhtyasa%2F9kupMwj%2BOU2QY6pgHQEaDm7Tpjpdm%2Fjxch%2BUuGVjFOkcgCUfZNNMprvwYXL%2B4JQO09ozd81%2BpBR61u4qVdjsyNMJWC7bK%2BvYU6x5zUYASwFzykDUMwNLewhBKx1ike9Azqy7hZ%2BJjT2oJAehz6QabAMZqN4JefFwPJJM6jyBi%2Bbx1%2B2i8kilw6g4Iic9sUGf74IxXvGS%2BxFYNfPU%2FV125eLTIgw71nvp2%2BNdnICsq%2BHK%2B4&X-Amz-Signature=5ba2f251143f8c0aac0bb9398ffecb6f66d225dee87c352454900424f7351a10&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cb0ac688aa85b17c&x-notion-source=api)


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
