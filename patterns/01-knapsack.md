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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QOXQNQQE%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T173513Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJIMEYCIQCWDautdqZgO2kEEC0VgXk9ApY80wFJAzZn1dxwHZkWpwIhAOLKXfnaRMDv3IQHYITJBp0pc5HiJ6kcitqKDUyK%2FYYEKo4ECBkQABoMNjM3NDIzMTgzODA1Igw8CdV908kmlayCzS4q6wMMuTRh05mJuo8KZKKNyjw1bmX%2FXPkBV6SqfSro6M4iOM3ybf5zn4HRXyzItFJ3UWwztkln4Nmsx2aTYrOfUZCmbksWCu%2BPLvRBYBoVcIjvvplgKjFoOo6%2F35gIV7fjyRpI71ktBOnk7N6%2BUJc5gnc1htRYCPiPsiR%2B48lRyqwgcMO6fw62EDYSRfUDdW39Kuq8qHXZOPqyTyF1UCodUhMYp%2Bc9obFcB9mQzrDk1ltrBYX7rk%2FQe2uV6R92Froxs7Gki3zLpO0nsPRYjzfF2JutbABLdoIpzscZKkdHCpljLQGK6YMHOXaPx0AiTH1Niph0amEgE6V9RXzRMuThhfSfZyXgksMcEh1xlOumx2ELd%2BLNLNEuL%2B6wCXVk5hPkipMv3sBEGOkJU2ztHxkHwyuCl35LPIuieQDRAeacuj%2B2T9vxaV%2FwlvEdV%2BrtQWuq8hgIvZkAm33nnmXDa11V%2BVrPerHG7umnpg2cwbAlNcU6Muql2HmsQH2xaQ8AUUwWwmYHwg1%2BD64%2Bzb%2BV8YJrI73mjpFWpL7RmkfeYbxekDRD%2BeZKnZ3HNSDHu%2BvceoWG0CvU5unWLtnffnk2TlAEDeqLTR8dcK1mXTn3w2e5MufoviFj0%2BKiKT7aZfgKntNuflmrr%2FRXw4cu0fjMUDD2o6XZBjqVARXcDQnvE%2Baq91y9Jpp5P1Mh3dBivm3QULFnFr%2FzuVQgzIaLagrlhWUm9Sx5eMSaNpECUMz0j%2FnQ7FSFKqkN9OdlLclWfKyKACMYw0LPMZZ%2BpyEPYeN%2BmuykGHeY0qjhaOjWtD6Vq5BzpNusz6fY%2BNG%2BQC28z4ET4b%2FgX%2BOlwgYxH7isZK6AqW5Is4147%2BMkN3%2B44%2Bh8&X-Amz-Signature=8b10ad188864326e7c7bdf337d9805a87cf457bebf474674146bbaeb41f8fb4a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=aa3f7b62e3269ea9&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QOXQNQQE%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T173513Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJIMEYCIQCWDautdqZgO2kEEC0VgXk9ApY80wFJAzZn1dxwHZkWpwIhAOLKXfnaRMDv3IQHYITJBp0pc5HiJ6kcitqKDUyK%2FYYEKo4ECBkQABoMNjM3NDIzMTgzODA1Igw8CdV908kmlayCzS4q6wMMuTRh05mJuo8KZKKNyjw1bmX%2FXPkBV6SqfSro6M4iOM3ybf5zn4HRXyzItFJ3UWwztkln4Nmsx2aTYrOfUZCmbksWCu%2BPLvRBYBoVcIjvvplgKjFoOo6%2F35gIV7fjyRpI71ktBOnk7N6%2BUJc5gnc1htRYCPiPsiR%2B48lRyqwgcMO6fw62EDYSRfUDdW39Kuq8qHXZOPqyTyF1UCodUhMYp%2Bc9obFcB9mQzrDk1ltrBYX7rk%2FQe2uV6R92Froxs7Gki3zLpO0nsPRYjzfF2JutbABLdoIpzscZKkdHCpljLQGK6YMHOXaPx0AiTH1Niph0amEgE6V9RXzRMuThhfSfZyXgksMcEh1xlOumx2ELd%2BLNLNEuL%2B6wCXVk5hPkipMv3sBEGOkJU2ztHxkHwyuCl35LPIuieQDRAeacuj%2B2T9vxaV%2FwlvEdV%2BrtQWuq8hgIvZkAm33nnmXDa11V%2BVrPerHG7umnpg2cwbAlNcU6Muql2HmsQH2xaQ8AUUwWwmYHwg1%2BD64%2Bzb%2BV8YJrI73mjpFWpL7RmkfeYbxekDRD%2BeZKnZ3HNSDHu%2BvceoWG0CvU5unWLtnffnk2TlAEDeqLTR8dcK1mXTn3w2e5MufoviFj0%2BKiKT7aZfgKntNuflmrr%2FRXw4cu0fjMUDD2o6XZBjqVARXcDQnvE%2Baq91y9Jpp5P1Mh3dBivm3QULFnFr%2FzuVQgzIaLagrlhWUm9Sx5eMSaNpECUMz0j%2FnQ7FSFKqkN9OdlLclWfKyKACMYw0LPMZZ%2BpyEPYeN%2BmuykGHeY0qjhaOjWtD6Vq5BzpNusz6fY%2BNG%2BQC28z4ET4b%2FgX%2BOlwgYxH7isZK6AqW5Is4147%2BMkN3%2B44%2Bh8&X-Amz-Signature=542b9723e7ba510018a65eed8655bf6c48023405c173a15004ca4c0b60eee998&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=aa9b52139a906ed6&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QOXQNQQE%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T173513Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJIMEYCIQCWDautdqZgO2kEEC0VgXk9ApY80wFJAzZn1dxwHZkWpwIhAOLKXfnaRMDv3IQHYITJBp0pc5HiJ6kcitqKDUyK%2FYYEKo4ECBkQABoMNjM3NDIzMTgzODA1Igw8CdV908kmlayCzS4q6wMMuTRh05mJuo8KZKKNyjw1bmX%2FXPkBV6SqfSro6M4iOM3ybf5zn4HRXyzItFJ3UWwztkln4Nmsx2aTYrOfUZCmbksWCu%2BPLvRBYBoVcIjvvplgKjFoOo6%2F35gIV7fjyRpI71ktBOnk7N6%2BUJc5gnc1htRYCPiPsiR%2B48lRyqwgcMO6fw62EDYSRfUDdW39Kuq8qHXZOPqyTyF1UCodUhMYp%2Bc9obFcB9mQzrDk1ltrBYX7rk%2FQe2uV6R92Froxs7Gki3zLpO0nsPRYjzfF2JutbABLdoIpzscZKkdHCpljLQGK6YMHOXaPx0AiTH1Niph0amEgE6V9RXzRMuThhfSfZyXgksMcEh1xlOumx2ELd%2BLNLNEuL%2B6wCXVk5hPkipMv3sBEGOkJU2ztHxkHwyuCl35LPIuieQDRAeacuj%2B2T9vxaV%2FwlvEdV%2BrtQWuq8hgIvZkAm33nnmXDa11V%2BVrPerHG7umnpg2cwbAlNcU6Muql2HmsQH2xaQ8AUUwWwmYHwg1%2BD64%2Bzb%2BV8YJrI73mjpFWpL7RmkfeYbxekDRD%2BeZKnZ3HNSDHu%2BvceoWG0CvU5unWLtnffnk2TlAEDeqLTR8dcK1mXTn3w2e5MufoviFj0%2BKiKT7aZfgKntNuflmrr%2FRXw4cu0fjMUDD2o6XZBjqVARXcDQnvE%2Baq91y9Jpp5P1Mh3dBivm3QULFnFr%2FzuVQgzIaLagrlhWUm9Sx5eMSaNpECUMz0j%2FnQ7FSFKqkN9OdlLclWfKyKACMYw0LPMZZ%2BpyEPYeN%2BmuykGHeY0qjhaOjWtD6Vq5BzpNusz6fY%2BNG%2BQC28z4ET4b%2FgX%2BOlwgYxH7isZK6AqW5Is4147%2BMkN3%2B44%2Bh8&X-Amz-Signature=202437f859cb95a0d390674812c0ade4a19590075d6fcf13e2f3ec7086bc59a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=77321df478924a85&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X3NPL5VN%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T173514Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJHMEUCIQDz0o2zEaKnr0z%2FLup1MV6eiisQYN1ZEEdyRnXYeMCvLgIgYKWM2kPLWxOSWhM53B7WwiJnIg8A8kMlcss9VDDTpaYqjgQIGRAAGgw2Mzc0MjMxODM4MDUiDF%2BDEi8SvoMTG0SJyirrA9nB7k1Hrm84FGjRCqmnRQ0PqjIVtNCjeNRouG6ONY%2Fp0ft4RJJm40ew49ur4rBDU4c5npFB1wqZWajbAlyeMJTmgxFf2oNr%2F36HYuV7HPzK%2B8PGk67BtYNAi8X%2BdskCIjtnczaGhnMA2cKisUhbgnte%2BgUqQatsk4jcDXzAEj%2BKQLKARipEz7yzb3%2FGr%2Bx00U%2FB%2BmXHiQijLyiAsW%2BSCvBGeG9WVRAIBkqG34yXovckPMZ3rwcaXX6cMenD73qFNrbcdkQYfYaJAbDLssuwMKIq1bmWpW1Dp19KFWHAKAH13QUxrmqtVbcm7i0gRGIwCfsEjbyJD3Pc2bed3QAWAFBHSJcw0%2B%2BUbtnnn1zf6zlN%2FZYDE6bSDaThOV7%2FBLUQHLFCWgYvvMU0oRVLv1RTVvjaHv8aEnvlV6Iksp%2FOzhTDvgeLlX9NlspRkNpEYi8QgJRWKGpmDYNH564PH%2BvKH4%2BvE8jD%2BT88Padji%2BGxbHiuhktrh9Br5gq0pFvt%2Ft4mRTJkvstiHa4GPCqdkl3BoudiyHzNs1Wa0%2Bx%2FxFezmBputsMQw88cjeeMjnPBSAes%2BCvPOf53m%2BNnSp273x4RM62vJ%2BTs0Urc8nh4cyj86tg8UcQ6lO4Ca4ZL1fehihMvb8LMz5y5zdp5NdP6MJGkpdkGOpYBXzfNLB767Xird%2FaejXupHOnK2f79fES1YRDzTklcgccAx%2BrdMNpVfjYfjdTniYHbx4nG1gVMtGEphtXmN7KScgorMVQlJPRh7Ez%2FeNjzDP06eVhqHS%2BbRIv0tejwoTEgwH2X1FN2tuS6EAgV2BjrRZ9XHXxFGeZ9%2FcRzlX6JDukvuX48oYK9yXE%2BUfBoslJr5mJ2c8r7&X-Amz-Signature=abfd4a0c7cf3d610209382f6ab3831b8eb0884ac83cb0561c77b595569acd73a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ee341d174c103f67&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X3NPL5VN%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T173514Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJHMEUCIQDz0o2zEaKnr0z%2FLup1MV6eiisQYN1ZEEdyRnXYeMCvLgIgYKWM2kPLWxOSWhM53B7WwiJnIg8A8kMlcss9VDDTpaYqjgQIGRAAGgw2Mzc0MjMxODM4MDUiDF%2BDEi8SvoMTG0SJyirrA9nB7k1Hrm84FGjRCqmnRQ0PqjIVtNCjeNRouG6ONY%2Fp0ft4RJJm40ew49ur4rBDU4c5npFB1wqZWajbAlyeMJTmgxFf2oNr%2F36HYuV7HPzK%2B8PGk67BtYNAi8X%2BdskCIjtnczaGhnMA2cKisUhbgnte%2BgUqQatsk4jcDXzAEj%2BKQLKARipEz7yzb3%2FGr%2Bx00U%2FB%2BmXHiQijLyiAsW%2BSCvBGeG9WVRAIBkqG34yXovckPMZ3rwcaXX6cMenD73qFNrbcdkQYfYaJAbDLssuwMKIq1bmWpW1Dp19KFWHAKAH13QUxrmqtVbcm7i0gRGIwCfsEjbyJD3Pc2bed3QAWAFBHSJcw0%2B%2BUbtnnn1zf6zlN%2FZYDE6bSDaThOV7%2FBLUQHLFCWgYvvMU0oRVLv1RTVvjaHv8aEnvlV6Iksp%2FOzhTDvgeLlX9NlspRkNpEYi8QgJRWKGpmDYNH564PH%2BvKH4%2BvE8jD%2BT88Padji%2BGxbHiuhktrh9Br5gq0pFvt%2Ft4mRTJkvstiHa4GPCqdkl3BoudiyHzNs1Wa0%2Bx%2FxFezmBputsMQw88cjeeMjnPBSAes%2BCvPOf53m%2BNnSp273x4RM62vJ%2BTs0Urc8nh4cyj86tg8UcQ6lO4Ca4ZL1fehihMvb8LMz5y5zdp5NdP6MJGkpdkGOpYBXzfNLB767Xird%2FaejXupHOnK2f79fES1YRDzTklcgccAx%2BrdMNpVfjYfjdTniYHbx4nG1gVMtGEphtXmN7KScgorMVQlJPRh7Ez%2FeNjzDP06eVhqHS%2BbRIv0tejwoTEgwH2X1FN2tuS6EAgV2BjrRZ9XHXxFGeZ9%2FcRzlX6JDukvuX48oYK9yXE%2BUfBoslJr5mJ2c8r7&X-Amz-Signature=382d1c26104b0d6158b04c0fcd9ade864a2a3359f179e239f4e205bc73f66001&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d1c3555119ed20c0&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X3NPL5VN%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T173514Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJHMEUCIQDz0o2zEaKnr0z%2FLup1MV6eiisQYN1ZEEdyRnXYeMCvLgIgYKWM2kPLWxOSWhM53B7WwiJnIg8A8kMlcss9VDDTpaYqjgQIGRAAGgw2Mzc0MjMxODM4MDUiDF%2BDEi8SvoMTG0SJyirrA9nB7k1Hrm84FGjRCqmnRQ0PqjIVtNCjeNRouG6ONY%2Fp0ft4RJJm40ew49ur4rBDU4c5npFB1wqZWajbAlyeMJTmgxFf2oNr%2F36HYuV7HPzK%2B8PGk67BtYNAi8X%2BdskCIjtnczaGhnMA2cKisUhbgnte%2BgUqQatsk4jcDXzAEj%2BKQLKARipEz7yzb3%2FGr%2Bx00U%2FB%2BmXHiQijLyiAsW%2BSCvBGeG9WVRAIBkqG34yXovckPMZ3rwcaXX6cMenD73qFNrbcdkQYfYaJAbDLssuwMKIq1bmWpW1Dp19KFWHAKAH13QUxrmqtVbcm7i0gRGIwCfsEjbyJD3Pc2bed3QAWAFBHSJcw0%2B%2BUbtnnn1zf6zlN%2FZYDE6bSDaThOV7%2FBLUQHLFCWgYvvMU0oRVLv1RTVvjaHv8aEnvlV6Iksp%2FOzhTDvgeLlX9NlspRkNpEYi8QgJRWKGpmDYNH564PH%2BvKH4%2BvE8jD%2BT88Padji%2BGxbHiuhktrh9Br5gq0pFvt%2Ft4mRTJkvstiHa4GPCqdkl3BoudiyHzNs1Wa0%2Bx%2FxFezmBputsMQw88cjeeMjnPBSAes%2BCvPOf53m%2BNnSp273x4RM62vJ%2BTs0Urc8nh4cyj86tg8UcQ6lO4Ca4ZL1fehihMvb8LMz5y5zdp5NdP6MJGkpdkGOpYBXzfNLB767Xird%2FaejXupHOnK2f79fES1YRDzTklcgccAx%2BrdMNpVfjYfjdTniYHbx4nG1gVMtGEphtXmN7KScgorMVQlJPRh7Ez%2FeNjzDP06eVhqHS%2BbRIv0tejwoTEgwH2X1FN2tuS6EAgV2BjrRZ9XHXxFGeZ9%2FcRzlX6JDukvuX48oYK9yXE%2BUfBoslJr5mJ2c8r7&X-Amz-Signature=8907075c7d987447ff9a70a271843c770a3dac9f552df3db924a12547e11b147&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=33ea9da29f09247c&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X3NPL5VN%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T173514Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJHMEUCIQDz0o2zEaKnr0z%2FLup1MV6eiisQYN1ZEEdyRnXYeMCvLgIgYKWM2kPLWxOSWhM53B7WwiJnIg8A8kMlcss9VDDTpaYqjgQIGRAAGgw2Mzc0MjMxODM4MDUiDF%2BDEi8SvoMTG0SJyirrA9nB7k1Hrm84FGjRCqmnRQ0PqjIVtNCjeNRouG6ONY%2Fp0ft4RJJm40ew49ur4rBDU4c5npFB1wqZWajbAlyeMJTmgxFf2oNr%2F36HYuV7HPzK%2B8PGk67BtYNAi8X%2BdskCIjtnczaGhnMA2cKisUhbgnte%2BgUqQatsk4jcDXzAEj%2BKQLKARipEz7yzb3%2FGr%2Bx00U%2FB%2BmXHiQijLyiAsW%2BSCvBGeG9WVRAIBkqG34yXovckPMZ3rwcaXX6cMenD73qFNrbcdkQYfYaJAbDLssuwMKIq1bmWpW1Dp19KFWHAKAH13QUxrmqtVbcm7i0gRGIwCfsEjbyJD3Pc2bed3QAWAFBHSJcw0%2B%2BUbtnnn1zf6zlN%2FZYDE6bSDaThOV7%2FBLUQHLFCWgYvvMU0oRVLv1RTVvjaHv8aEnvlV6Iksp%2FOzhTDvgeLlX9NlspRkNpEYi8QgJRWKGpmDYNH564PH%2BvKH4%2BvE8jD%2BT88Padji%2BGxbHiuhktrh9Br5gq0pFvt%2Ft4mRTJkvstiHa4GPCqdkl3BoudiyHzNs1Wa0%2Bx%2FxFezmBputsMQw88cjeeMjnPBSAes%2BCvPOf53m%2BNnSp273x4RM62vJ%2BTs0Urc8nh4cyj86tg8UcQ6lO4Ca4ZL1fehihMvb8LMz5y5zdp5NdP6MJGkpdkGOpYBXzfNLB767Xird%2FaejXupHOnK2f79fES1YRDzTklcgccAx%2BrdMNpVfjYfjdTniYHbx4nG1gVMtGEphtXmN7KScgorMVQlJPRh7Ez%2FeNjzDP06eVhqHS%2BbRIv0tejwoTEgwH2X1FN2tuS6EAgV2BjrRZ9XHXxFGeZ9%2FcRzlX6JDukvuX48oYK9yXE%2BUfBoslJr5mJ2c8r7&X-Amz-Signature=522ebc56f2036a4cdedc1a30e216b10448b53951c33961d156afeb19f64299e1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8d654ac843a693c3&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TWNBM2NS%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T173514Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJHMEUCIFzZqTdFB3xBaJouDcID3kM46vU53exadbXuzhRG3%2BPzAiEAzur009%2Flkdz6pypbjTOd9bv5QOJanGlVuTXl3Cm%2FiS4qjgQIGRAAGgw2Mzc0MjMxODM4MDUiDFfIwUkl%2BWyIrMU83SrrA52gzCbiy2BIWIzYCn%2FIOAseLnWfOmLYb5ljESp3Hr2DzZHrLGbl8o2YVCwGqrh3dY1QtvEiNhCc%2BGj7LtR3tNmqZVE6QGXouUWpraebnW0KjzgpplzEw%2BJIG8BZLcPnjK%2B2QfsyD07XqZIypxfJpkwCqHifccyVx1snx4e0LDBRd8qSX9QkRLRMqRSvFS0nMvGmihJ6tGhYvLfQ5VZEkkmgVhvUM4jWKfqZBilWaL2%2FsRxEqebMpRlN7mJ%2BEQCbe83BumPOGK8hgPOMsWiqelzkeiuWimZAxGpMufFCdEYBGbE1b9WU9pm6jrig1K7OhAmA6Ctuq1K7UXpfyyAk50SruH4gOHh2%2FCqTNdG0h1JBRPM7PC9mkjYs4gNmt9XCZ1VreLE78TkVhnAHUrWUzE4Vxt5HzmhEHX2MPsl7ylG%2Bna3EJMDOgZavn9GmJfyhRtd0EbLjgnBmvj2EoKDpTlG8nG%2BEkMo3lYFuFFhUvmtRB%2BKS3LxMyyIAok9rSSAmL7h28WIOuESSMba2COvzmofP7%2BZOdXV3u4VCb9ushncD5jLYRX3IIFidu9QPMw59vxr1h16TC29u5%2FZEKcW1S18eUyLMfOTQ1PyHffXBy4ylPeLDvo53KtnLgwK1IjmxseCZyrMQ0qszjH3hMOCnpdkGOpYB%2BTmI%2B9ZncczvGOnWnmJMvtIPeuLvYLKtPpbDvPI5p66biMPm6UnBGxRoZjecOE5L%2BieVSP2OYulitPKDoFvnARxDpKe%2FB%2FYtTR%2BFUVAExHzkihcvvKCvqIxwAvcjz%2B6mSxeICFEkS8x717tSnqjUFTBFqMFJTNc6TvwFlQ8VDGQ3%2Be8MIHEmowIHgq2W9wJ02mSyw3ki&X-Amz-Signature=16c7dce142babab3efb75ae69cd50b11f9aea718a551d0bc6bfdc674861b6250&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d539b67869253df1&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XR72AFWJ%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T173514Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJIMEYCIQDBC%2BzdOVqBlOSsVJIm2D%2BU6y1WPMz8%2BkefqfSEhWK3%2BAIhAIQYB0mxEzc%2Fy7vWecGgMuCCc%2BxhAZgALnhIPnDQrnv1Ko4ECBkQABoMNjM3NDIzMTgzODA1IgwCi1ozudQK8hNHXl4q6wPIS5jJ%2BaHprR9JWD%2Bi1tD5VsB6X6TKd9H85yqmJYFfmqMO8vUUZD77WGQYz0otpcF%2FTAQkqR3tIKMLFpj2h86tMuDUN1iILw5cDMku4%2BCV9w55DBTLLgxaW%2BstF76he7QSam%2Bt49nzxO1H2c%2FKRnqRTzR39EOmoigdrxEQ9vOgDJCDBXcOgzjzLVlGnamDptEDZgKSErAN3ZK7sVjc8ejg6yfWSmlxWPHQy4Dd6G%2Foy4AenJGokeAVEvHSWUSqtTHNH6EfWdfsnQxRitz7sEyikAxLP69zuSz6ZO4OkZcJzy8N%2BtQWOHY9XDtpjL4dYXbdZowya6OZpHAHNT2BicNEhdBQhofqulmHFFwQkRw9u4crEK8E7isluSlcWtGmew4vq3rJdtlR3mNGuJ7R1ZtT%2F9vADIkee5czCaZbQ%2F5UF%2FZY8EJiRzQdNk1bR5l3xAVQ92vbQQ0kZoHI6ejTqUbfSNChCw4YjZcrs8a24yKLeppkIIkt6Q8g4mWAEcvdeSBkrOIk%2BYI5B6kLdLL%2B%2FeqW21ANJV9r643bzS4Kek8eCUwi5XLssiu5Xzqe2CReoVo3QkYuVKoEVpb%2FjnWfWpnxPikqG9vY0XRo0MGiDT%2BDKfBLvRL8f%2FWKCC5NYxSk6Wq%2BfK1a8ErFpuwKlzD0o6XZBjqVAYfCxrT3L8ZJ9O9yjjGRy442z6DpRAxvTXTf39V1YplsBO3WBw0VckJ8bvZfSwbpnCePcKHOJHLq3yo%2FP4obsAhzw%2FLYhMTqwpsgxOnzaFnV%2B8MsFFK4%2BqSabrPE2JQxcZ0HcIuoy8pMA%2F4%2Fi%2B%2FfNIXlD8bzz%2FcohtULJfeIBd3H2FosvyMfoBU5FsFeQOIBJHBsHLdC&X-Amz-Signature=816a76c3b3dc71777ab83927ebbc213436fb28455ccb66ca5d69cab89778a0bc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b824198049523822&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XR72AFWJ%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T173514Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJIMEYCIQDBC%2BzdOVqBlOSsVJIm2D%2BU6y1WPMz8%2BkefqfSEhWK3%2BAIhAIQYB0mxEzc%2Fy7vWecGgMuCCc%2BxhAZgALnhIPnDQrnv1Ko4ECBkQABoMNjM3NDIzMTgzODA1IgwCi1ozudQK8hNHXl4q6wPIS5jJ%2BaHprR9JWD%2Bi1tD5VsB6X6TKd9H85yqmJYFfmqMO8vUUZD77WGQYz0otpcF%2FTAQkqR3tIKMLFpj2h86tMuDUN1iILw5cDMku4%2BCV9w55DBTLLgxaW%2BstF76he7QSam%2Bt49nzxO1H2c%2FKRnqRTzR39EOmoigdrxEQ9vOgDJCDBXcOgzjzLVlGnamDptEDZgKSErAN3ZK7sVjc8ejg6yfWSmlxWPHQy4Dd6G%2Foy4AenJGokeAVEvHSWUSqtTHNH6EfWdfsnQxRitz7sEyikAxLP69zuSz6ZO4OkZcJzy8N%2BtQWOHY9XDtpjL4dYXbdZowya6OZpHAHNT2BicNEhdBQhofqulmHFFwQkRw9u4crEK8E7isluSlcWtGmew4vq3rJdtlR3mNGuJ7R1ZtT%2F9vADIkee5czCaZbQ%2F5UF%2FZY8EJiRzQdNk1bR5l3xAVQ92vbQQ0kZoHI6ejTqUbfSNChCw4YjZcrs8a24yKLeppkIIkt6Q8g4mWAEcvdeSBkrOIk%2BYI5B6kLdLL%2B%2FeqW21ANJV9r643bzS4Kek8eCUwi5XLssiu5Xzqe2CReoVo3QkYuVKoEVpb%2FjnWfWpnxPikqG9vY0XRo0MGiDT%2BDKfBLvRL8f%2FWKCC5NYxSk6Wq%2BfK1a8ErFpuwKlzD0o6XZBjqVAYfCxrT3L8ZJ9O9yjjGRy442z6DpRAxvTXTf39V1YplsBO3WBw0VckJ8bvZfSwbpnCePcKHOJHLq3yo%2FP4obsAhzw%2FLYhMTqwpsgxOnzaFnV%2B8MsFFK4%2BqSabrPE2JQxcZ0HcIuoy8pMA%2F4%2Fi%2B%2FfNIXlD8bzz%2FcohtULJfeIBd3H2FosvyMfoBU5FsFeQOIBJHBsHLdC&X-Amz-Signature=8fee6edd47c4c97cca0a8ad013b543a9861990df17ba389fa3ecf95c8743c680&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fa87941b0b94d57f&x-notion-source=api)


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
