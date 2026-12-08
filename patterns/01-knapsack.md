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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZJS4MGKH%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T200105Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBwaCXVzLXdlc3QtMiJHMEUCICJE3dA4QfGo7F4Bq3AA%2F8%2F7Gvs7l%2BoxJCSgA5i828WjAiEA51etggMDmfegizWIdAxynZTmqrYMaWVR11%2BBhXM3rMgqiAQI5P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNAb%2BkxnaJB9cSulVSrcA8etn6vkQO02EEJcfxo9KiUDqPiDhZtxxFoUNgRrVac6%2BOmDbuJX0dwY5JpMgsUu%2BtR63uHgndGvYiR6JIeka7IZMzuZBqDF5Sn1qewZwtNpqCznjEoXV5fvvQl2flpBDgvhkpQY3DQ%2BTNLPg%2BNL7s5TwbbwEp%2BZRjQD%2BD9OvpHusJLtQ3lBO141hKq5uN8N%2FCDtNEdfEcDjvnxEUZ69Uhq3jJK%2BH0NXmunLdQwE8SvWO98TZSgUj8QEEO5BRawJ79%2Bqjby1mL%2BDyKSv%2FMFR%2BqQdoI%2FTQjtY47QP2aAwst8%2FQ9VznxepZdVCz9aSm5TE5s31b19ppfF3YV6zjyireJyov50qE3rxJB0grTOIfyMI8f28HHANa00FmMPz2QZe5Q1YRlxKqmbXDlH8ZgU6BUvwn6l7DX69ciRl8SJY0E%2FKBxXA0tU%2FJzH6WQStjBNBVqjCVjhr6od9sLryZJDzcyEyvSKc7UKQmTqQHMU3T6G0YJMSY0rwHYDzhpIvU31ZKgwabkOURKMDOMtbo7%2BYyfaAL4399Yf3%2B6zMDKfN5OKojuT7d8KaBg8aYwRtab1%2BIZD9XpOfS2cTNI3Hf9bkguWWq%2FVaf1EYmbX4U4pNdwrokCSVeS%2Fgi9RvtP9qMLm64dgGOqUBBLAqDbfT1VXLtRL68vi0JgfgntDq2u1zw6MgEJ%2FDHaHswWhOyAz8YGoKoAJcOQFfeslmRmY1LEniSDTM3%2B3%2FpnqtTEZTswC6nNm3A0xgBLqMputPMHyxqWs1RWQdrpXEcRiC8szgIuxA7rgOAiQaVafGp0ISM4tC3D8uZWvMmB9OTZj8yAuj8Y3v2aq6NUsnDbgJQGs4Hre3YRHkvsmWAdvVFIkk&X-Amz-Signature=948d130101ca96a96ddeedb33336ad15ecc7568d65533ba4759257774e3b2adb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZJS4MGKH%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T200105Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBwaCXVzLXdlc3QtMiJHMEUCICJE3dA4QfGo7F4Bq3AA%2F8%2F7Gvs7l%2BoxJCSgA5i828WjAiEA51etggMDmfegizWIdAxynZTmqrYMaWVR11%2BBhXM3rMgqiAQI5P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNAb%2BkxnaJB9cSulVSrcA8etn6vkQO02EEJcfxo9KiUDqPiDhZtxxFoUNgRrVac6%2BOmDbuJX0dwY5JpMgsUu%2BtR63uHgndGvYiR6JIeka7IZMzuZBqDF5Sn1qewZwtNpqCznjEoXV5fvvQl2flpBDgvhkpQY3DQ%2BTNLPg%2BNL7s5TwbbwEp%2BZRjQD%2BD9OvpHusJLtQ3lBO141hKq5uN8N%2FCDtNEdfEcDjvnxEUZ69Uhq3jJK%2BH0NXmunLdQwE8SvWO98TZSgUj8QEEO5BRawJ79%2Bqjby1mL%2BDyKSv%2FMFR%2BqQdoI%2FTQjtY47QP2aAwst8%2FQ9VznxepZdVCz9aSm5TE5s31b19ppfF3YV6zjyireJyov50qE3rxJB0grTOIfyMI8f28HHANa00FmMPz2QZe5Q1YRlxKqmbXDlH8ZgU6BUvwn6l7DX69ciRl8SJY0E%2FKBxXA0tU%2FJzH6WQStjBNBVqjCVjhr6od9sLryZJDzcyEyvSKc7UKQmTqQHMU3T6G0YJMSY0rwHYDzhpIvU31ZKgwabkOURKMDOMtbo7%2BYyfaAL4399Yf3%2B6zMDKfN5OKojuT7d8KaBg8aYwRtab1%2BIZD9XpOfS2cTNI3Hf9bkguWWq%2FVaf1EYmbX4U4pNdwrokCSVeS%2Fgi9RvtP9qMLm64dgGOqUBBLAqDbfT1VXLtRL68vi0JgfgntDq2u1zw6MgEJ%2FDHaHswWhOyAz8YGoKoAJcOQFfeslmRmY1LEniSDTM3%2B3%2FpnqtTEZTswC6nNm3A0xgBLqMputPMHyxqWs1RWQdrpXEcRiC8szgIuxA7rgOAiQaVafGp0ISM4tC3D8uZWvMmB9OTZj8yAuj8Y3v2aq6NUsnDbgJQGs4Hre3YRHkvsmWAdvVFIkk&X-Amz-Signature=b86dc8d64871b77ed68755c638e6353faae83fb73a7feffa92046b26eb6e7b73&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZJS4MGKH%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T200105Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBwaCXVzLXdlc3QtMiJHMEUCICJE3dA4QfGo7F4Bq3AA%2F8%2F7Gvs7l%2BoxJCSgA5i828WjAiEA51etggMDmfegizWIdAxynZTmqrYMaWVR11%2BBhXM3rMgqiAQI5P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNAb%2BkxnaJB9cSulVSrcA8etn6vkQO02EEJcfxo9KiUDqPiDhZtxxFoUNgRrVac6%2BOmDbuJX0dwY5JpMgsUu%2BtR63uHgndGvYiR6JIeka7IZMzuZBqDF5Sn1qewZwtNpqCznjEoXV5fvvQl2flpBDgvhkpQY3DQ%2BTNLPg%2BNL7s5TwbbwEp%2BZRjQD%2BD9OvpHusJLtQ3lBO141hKq5uN8N%2FCDtNEdfEcDjvnxEUZ69Uhq3jJK%2BH0NXmunLdQwE8SvWO98TZSgUj8QEEO5BRawJ79%2Bqjby1mL%2BDyKSv%2FMFR%2BqQdoI%2FTQjtY47QP2aAwst8%2FQ9VznxepZdVCz9aSm5TE5s31b19ppfF3YV6zjyireJyov50qE3rxJB0grTOIfyMI8f28HHANa00FmMPz2QZe5Q1YRlxKqmbXDlH8ZgU6BUvwn6l7DX69ciRl8SJY0E%2FKBxXA0tU%2FJzH6WQStjBNBVqjCVjhr6od9sLryZJDzcyEyvSKc7UKQmTqQHMU3T6G0YJMSY0rwHYDzhpIvU31ZKgwabkOURKMDOMtbo7%2BYyfaAL4399Yf3%2B6zMDKfN5OKojuT7d8KaBg8aYwRtab1%2BIZD9XpOfS2cTNI3Hf9bkguWWq%2FVaf1EYmbX4U4pNdwrokCSVeS%2Fgi9RvtP9qMLm64dgGOqUBBLAqDbfT1VXLtRL68vi0JgfgntDq2u1zw6MgEJ%2FDHaHswWhOyAz8YGoKoAJcOQFfeslmRmY1LEniSDTM3%2B3%2FpnqtTEZTswC6nNm3A0xgBLqMputPMHyxqWs1RWQdrpXEcRiC8szgIuxA7rgOAiQaVafGp0ISM4tC3D8uZWvMmB9OTZj8yAuj8Y3v2aq6NUsnDbgJQGs4Hre3YRHkvsmWAdvVFIkk&X-Amz-Signature=1e488e81127db9eee8655e878ea2ba98845382ac3f89842def0a91f1848ee84f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q56OY7WQ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T200105Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBwaCXVzLXdlc3QtMiJIMEYCIQCai23VZMzUAuTH66vd0e5ji37Pyot5eWuwJbbK59wAHQIhANi1tCwxVdcgEW4X2JtKwe7G6vNhBb45kH0cNUmJYUqfKogECOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwC9v2Ex0p0iDfWekQq3APIgNz7%2FODEVmS%2B4UMB0jnch0y%2BHgab9CuTOuFWaIpSix7bfqnkg0I9HNBXAWvDh4VAH9DxnMwSwwYbC8E9n1V%2BH3QO4GnCA6OsSOWhn2Ohxqi8uqsqg0O3eBOJ60uaB201BIYWCY0U7qdkJv4zsz66b%2F3CDO8%2Fzxr5StwFl4fzuyXVtJMDo20vHggh4X6R9j%2BpVQTjbjCkxtTbMszPI8dbAq2%2BA4SoFxmOHzTCPvDu2DEedyx%2F39spJStQZUGaMq1QxXsV3vmQjRsBaVvFFezGmgxPvdYN32hLLgmM4SJnZY9ZGIrd3K5iGZ%2F0JX70%2FXU6eTonT02EAkQh%2FilrqCKdMVGHp%2FbWDTquLoCuKuLL7kCRd%2BQnxnsJ5vahhgPFa9bE%2BkRzRUnc9R8xi3OAl0AVPEJEZPkpv6b4Vt5LP2zl1%2B%2BzOiVHi69KRl6%2BBKCYIg7jtHmLeGOPQBsCCVp2l3ozDcfi1YPFB%2BSUp22auVTK6Zz9ky7iFFXFS8vdRVgF77hFlTobxlQ0NW2duH2f4fU3suR%2BkXDpeMtYhpeTvWyG7j0KgRkZDa3ZWGBnWsGe5Xb7KHbqate2hV9ddCk9qMPKRysUX%2FT8VUUGY1TpDzgCIKf%2FYke%2F7ez073H7EDDiueHYBjqkAalchsbP5ioPzti5toDi2RalJUHPfbbuj1%2FgAUTcGTxF%2F%2BNkEehFa8Sl5zr1f%2B7mZtmLXEgcfUKkBUIZOPE94sjmHe4%2FlHGHBr1mxJOZ3pDbQuWza2K%2FDwDe5XE%2FEJtc%2B6eIZco3fmxLvFEDF9V7DqZnPAo7NO42%2FhWFgeNal31aROFwCVF5UGUQY5TfECWnSMNuXi%2BY3CF85jMY6lC5vIbuV6%2FI&X-Amz-Signature=c6b1abb31e833f6fdf0caaa19281ce97f0832dd077d0279df3e61606e7844c6e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q56OY7WQ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T200105Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBwaCXVzLXdlc3QtMiJIMEYCIQCai23VZMzUAuTH66vd0e5ji37Pyot5eWuwJbbK59wAHQIhANi1tCwxVdcgEW4X2JtKwe7G6vNhBb45kH0cNUmJYUqfKogECOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwC9v2Ex0p0iDfWekQq3APIgNz7%2FODEVmS%2B4UMB0jnch0y%2BHgab9CuTOuFWaIpSix7bfqnkg0I9HNBXAWvDh4VAH9DxnMwSwwYbC8E9n1V%2BH3QO4GnCA6OsSOWhn2Ohxqi8uqsqg0O3eBOJ60uaB201BIYWCY0U7qdkJv4zsz66b%2F3CDO8%2Fzxr5StwFl4fzuyXVtJMDo20vHggh4X6R9j%2BpVQTjbjCkxtTbMszPI8dbAq2%2BA4SoFxmOHzTCPvDu2DEedyx%2F39spJStQZUGaMq1QxXsV3vmQjRsBaVvFFezGmgxPvdYN32hLLgmM4SJnZY9ZGIrd3K5iGZ%2F0JX70%2FXU6eTonT02EAkQh%2FilrqCKdMVGHp%2FbWDTquLoCuKuLL7kCRd%2BQnxnsJ5vahhgPFa9bE%2BkRzRUnc9R8xi3OAl0AVPEJEZPkpv6b4Vt5LP2zl1%2B%2BzOiVHi69KRl6%2BBKCYIg7jtHmLeGOPQBsCCVp2l3ozDcfi1YPFB%2BSUp22auVTK6Zz9ky7iFFXFS8vdRVgF77hFlTobxlQ0NW2duH2f4fU3suR%2BkXDpeMtYhpeTvWyG7j0KgRkZDa3ZWGBnWsGe5Xb7KHbqate2hV9ddCk9qMPKRysUX%2FT8VUUGY1TpDzgCIKf%2FYke%2F7ez073H7EDDiueHYBjqkAalchsbP5ioPzti5toDi2RalJUHPfbbuj1%2FgAUTcGTxF%2F%2BNkEehFa8Sl5zr1f%2B7mZtmLXEgcfUKkBUIZOPE94sjmHe4%2FlHGHBr1mxJOZ3pDbQuWza2K%2FDwDe5XE%2FEJtc%2B6eIZco3fmxLvFEDF9V7DqZnPAo7NO42%2FhWFgeNal31aROFwCVF5UGUQY5TfECWnSMNuXi%2BY3CF85jMY6lC5vIbuV6%2FI&X-Amz-Signature=8c94fd1060b9b06cedf0d8b0c34603e3767038483deeb48df59b75d17e1d22e5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q56OY7WQ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T200105Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBwaCXVzLXdlc3QtMiJIMEYCIQCai23VZMzUAuTH66vd0e5ji37Pyot5eWuwJbbK59wAHQIhANi1tCwxVdcgEW4X2JtKwe7G6vNhBb45kH0cNUmJYUqfKogECOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwC9v2Ex0p0iDfWekQq3APIgNz7%2FODEVmS%2B4UMB0jnch0y%2BHgab9CuTOuFWaIpSix7bfqnkg0I9HNBXAWvDh4VAH9DxnMwSwwYbC8E9n1V%2BH3QO4GnCA6OsSOWhn2Ohxqi8uqsqg0O3eBOJ60uaB201BIYWCY0U7qdkJv4zsz66b%2F3CDO8%2Fzxr5StwFl4fzuyXVtJMDo20vHggh4X6R9j%2BpVQTjbjCkxtTbMszPI8dbAq2%2BA4SoFxmOHzTCPvDu2DEedyx%2F39spJStQZUGaMq1QxXsV3vmQjRsBaVvFFezGmgxPvdYN32hLLgmM4SJnZY9ZGIrd3K5iGZ%2F0JX70%2FXU6eTonT02EAkQh%2FilrqCKdMVGHp%2FbWDTquLoCuKuLL7kCRd%2BQnxnsJ5vahhgPFa9bE%2BkRzRUnc9R8xi3OAl0AVPEJEZPkpv6b4Vt5LP2zl1%2B%2BzOiVHi69KRl6%2BBKCYIg7jtHmLeGOPQBsCCVp2l3ozDcfi1YPFB%2BSUp22auVTK6Zz9ky7iFFXFS8vdRVgF77hFlTobxlQ0NW2duH2f4fU3suR%2BkXDpeMtYhpeTvWyG7j0KgRkZDa3ZWGBnWsGe5Xb7KHbqate2hV9ddCk9qMPKRysUX%2FT8VUUGY1TpDzgCIKf%2FYke%2F7ez073H7EDDiueHYBjqkAalchsbP5ioPzti5toDi2RalJUHPfbbuj1%2FgAUTcGTxF%2F%2BNkEehFa8Sl5zr1f%2B7mZtmLXEgcfUKkBUIZOPE94sjmHe4%2FlHGHBr1mxJOZ3pDbQuWza2K%2FDwDe5XE%2FEJtc%2B6eIZco3fmxLvFEDF9V7DqZnPAo7NO42%2FhWFgeNal31aROFwCVF5UGUQY5TfECWnSMNuXi%2BY3CF85jMY6lC5vIbuV6%2FI&X-Amz-Signature=b448bfb0e6cda1b0cbfe2951d3d9a8f8b0da59caab79cd1ff257b3322ff9d219&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q56OY7WQ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T200105Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBwaCXVzLXdlc3QtMiJIMEYCIQCai23VZMzUAuTH66vd0e5ji37Pyot5eWuwJbbK59wAHQIhANi1tCwxVdcgEW4X2JtKwe7G6vNhBb45kH0cNUmJYUqfKogECOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwC9v2Ex0p0iDfWekQq3APIgNz7%2FODEVmS%2B4UMB0jnch0y%2BHgab9CuTOuFWaIpSix7bfqnkg0I9HNBXAWvDh4VAH9DxnMwSwwYbC8E9n1V%2BH3QO4GnCA6OsSOWhn2Ohxqi8uqsqg0O3eBOJ60uaB201BIYWCY0U7qdkJv4zsz66b%2F3CDO8%2Fzxr5StwFl4fzuyXVtJMDo20vHggh4X6R9j%2BpVQTjbjCkxtTbMszPI8dbAq2%2BA4SoFxmOHzTCPvDu2DEedyx%2F39spJStQZUGaMq1QxXsV3vmQjRsBaVvFFezGmgxPvdYN32hLLgmM4SJnZY9ZGIrd3K5iGZ%2F0JX70%2FXU6eTonT02EAkQh%2FilrqCKdMVGHp%2FbWDTquLoCuKuLL7kCRd%2BQnxnsJ5vahhgPFa9bE%2BkRzRUnc9R8xi3OAl0AVPEJEZPkpv6b4Vt5LP2zl1%2B%2BzOiVHi69KRl6%2BBKCYIg7jtHmLeGOPQBsCCVp2l3ozDcfi1YPFB%2BSUp22auVTK6Zz9ky7iFFXFS8vdRVgF77hFlTobxlQ0NW2duH2f4fU3suR%2BkXDpeMtYhpeTvWyG7j0KgRkZDa3ZWGBnWsGe5Xb7KHbqate2hV9ddCk9qMPKRysUX%2FT8VUUGY1TpDzgCIKf%2FYke%2F7ez073H7EDDiueHYBjqkAalchsbP5ioPzti5toDi2RalJUHPfbbuj1%2FgAUTcGTxF%2F%2BNkEehFa8Sl5zr1f%2B7mZtmLXEgcfUKkBUIZOPE94sjmHe4%2FlHGHBr1mxJOZ3pDbQuWza2K%2FDwDe5XE%2FEJtc%2B6eIZco3fmxLvFEDF9V7DqZnPAo7NO42%2FhWFgeNal31aROFwCVF5UGUQY5TfECWnSMNuXi%2BY3CF85jMY6lC5vIbuV6%2FI&X-Amz-Signature=75e359a46ac9c1a602b9882f4e7d3f7590fa181982de3a7f6016b9e350436bb5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YHQTGSHB%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T200106Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBwaCXVzLXdlc3QtMiJHMEUCIQCKgPLBtdqXZrzKCVK4bbF42SVfkw93kjP6O2LX5HFulwIgZ2Z4uqhEAunOoSOe4buYHe52cnMxCRyPcn9wf%2F4dk34qiAQI5P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIdtKeSxreGjnbnLvyrcA1LQ0Ha3m1DfuaXPLteMj9FjYydSiY7AJkmDh%2FM7Y4CSFwbojJjfeLZKJx1c2RvUGUYhUV49ic5s7s9%2BYr%2B2hXAyr%2FcbRJ2%2BDFVLemZoh9t3MrxvAekkjA2kABfPkN82QhuRz0asSqThqHG3d2bZF5GiKw%2BB%2BwY5f9SHR6UFCulrcdy%2BR0WiWpn1qSrnRixgBue7xADM4dWxrf%2BZE7RWS5YTTCfvTBisNqw0sQg4ATph%2B8H1ocUb4GFPahajC7ahCr7IvaLAEzflq8bbfOEVLYUrUrtizgKkYGxWMyrQ%2FMiQHRsIZny8zDYxpVaoXhSFKYeg%2FC6WJi9kX%2BAC3Z4KliXxT1wGTlCp3xjKsdYwl78%2Fmz2UzcG%2FEZBHgvOQG0PMvB26TqnA5qwXBXs5wl6rWAthIhy90M1uQ8bGd4KqiB%2FwrqGrA1iFwxLeaUXMkpsD2WO8fU6NT4a6gbjhQ8IOSM65T57riwgggKN6Z78jZky%2FyWNwsO46BT2b8lruTpbViBjqd5S86IEXLqUsaRekgXTINf7pWImHTPGfpGMvmpur7uRp%2FC6WcwSIhHEEh1RBIFQHhwRwxxlu9xar9uOmyewhW%2FczGSF5i78csX2b49aJlojVW66p7QegPrpWMIG54dgGOqUBWMIRaxocvEJdxF7PJ7YzqOydIsvV1YAE78A1zh%2FgGPz4d26ZNV1O0KKiP%2FOJenMJ4AvdHxMeSgaVSbTqI1vHJWm4VBd8ex4YoKpkQrQxNbQa5eRcjxj%2FhS3VbgfBwPeCEArM3BMpdaKpM0L93H2a4lYwJ9QMjeSlc8WfDjzFVOfvV47%2BEXJAkvBAZ6EpNhOs1JeqnYd8i3OjXnHeTGuLWJydYbkp&X-Amz-Signature=8fa1bf69fceee81bdeb4d023f7dd01183e3d8f1a768ffe09b1f16904a290b49b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q3OJBXS3%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T200106Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBwaCXVzLXdlc3QtMiJIMEYCIQCANVBp%2F3OebByzyIMiUdkvNf0Czk8wL%2FUCAu%2FVVH1iSwIhAMVPPT3dGQAJQ5%2FYjcT6In2Lxb%2FzWGD9Lag%2FHX6JbQ9uKogECOX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyvhbBHCgPlWq8L7U4q3AMlXC2ztU51g4mErZPXTGUifUd0zo0Zo1WJZxF7MEPsa%2BKMKBU04sKeACNtxfi5yC8iKeRjuAPmrgpOuj9Pedv9eh60vl2wwDh0t5EOIcDyArHh5eMDjjiu21yu2%2FSbDCXBVYCeHIKUY8B6RFHs4DcIvA89hxPKVMwpHh3S3adw42s0a2zAl5cbHneCP6KFn4r9GCVk%2BYCFvr4JjngE4gAM8wduTZbGvTORbtCIvDR4Yr7PyN5UVcowG7B6JZXAw%2FrSRGy96KiTzlTZRuZUCdHS39Q5ISEeOi1vaCcg%2B7hJ392q7CLAc4wa8EDEj3DxGxNWhi9orwDrJfri%2BJhSBxZVDkBdrr%2FQUugf3BUgWQDZ%2BgV5uZCEwkTU9dACv9TZzbZKMJrRbBHbEmtBcz1ZFlZmtY%2Bj5hpPyXc9Mrvla7h8QnIj45mgDik9bSoSxXUBg%2BZa23OU5W9tPUdAKel1bpavKu%2FjrODzLzXCDfIfOh8%2FcZKM04BBLLQpp8viz%2FtXyaVH75O6VvZPAHX1MG8ykU4Sz00050aW1RrC2WQ5A1%2BoZyVNl5eXwSh7PvewyaGpLGWaiWst%2FDIjXxOQ750EeBCmoRV5ct%2BQYZ6FidndNIJ6%2F1aaqBV7hDst%2BmfYLTC%2BueHYBjqkAUzd3oBaPa4ra4DoXWpcby2b75BSpHX4Thk%2BaTkRo4u2FrF%2FnMVzSd1o4dFSAzjIymFeqWFRJ%2BmC8isFKNCnDPcYrsExUoR4126Fgk67R2IeV1JUZw4uSjrqyi2RRGc1RZyhCICVelsZ44iRAc5%2Fwc51BFJCCxO9CgI2DvYZ0m8Wg9opffYVBT0vVC1j6JFI7RLtRGj1fGtWcNaMz9QfY9yBctS8&X-Amz-Signature=5ad2e51baebef659af945bc51d9571924594ec027625d9899a3f4856ad29a44e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q3OJBXS3%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T200106Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBwaCXVzLXdlc3QtMiJIMEYCIQCANVBp%2F3OebByzyIMiUdkvNf0Czk8wL%2FUCAu%2FVVH1iSwIhAMVPPT3dGQAJQ5%2FYjcT6In2Lxb%2FzWGD9Lag%2FHX6JbQ9uKogECOX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyvhbBHCgPlWq8L7U4q3AMlXC2ztU51g4mErZPXTGUifUd0zo0Zo1WJZxF7MEPsa%2BKMKBU04sKeACNtxfi5yC8iKeRjuAPmrgpOuj9Pedv9eh60vl2wwDh0t5EOIcDyArHh5eMDjjiu21yu2%2FSbDCXBVYCeHIKUY8B6RFHs4DcIvA89hxPKVMwpHh3S3adw42s0a2zAl5cbHneCP6KFn4r9GCVk%2BYCFvr4JjngE4gAM8wduTZbGvTORbtCIvDR4Yr7PyN5UVcowG7B6JZXAw%2FrSRGy96KiTzlTZRuZUCdHS39Q5ISEeOi1vaCcg%2B7hJ392q7CLAc4wa8EDEj3DxGxNWhi9orwDrJfri%2BJhSBxZVDkBdrr%2FQUugf3BUgWQDZ%2BgV5uZCEwkTU9dACv9TZzbZKMJrRbBHbEmtBcz1ZFlZmtY%2Bj5hpPyXc9Mrvla7h8QnIj45mgDik9bSoSxXUBg%2BZa23OU5W9tPUdAKel1bpavKu%2FjrODzLzXCDfIfOh8%2FcZKM04BBLLQpp8viz%2FtXyaVH75O6VvZPAHX1MG8ykU4Sz00050aW1RrC2WQ5A1%2BoZyVNl5eXwSh7PvewyaGpLGWaiWst%2FDIjXxOQ750EeBCmoRV5ct%2BQYZ6FidndNIJ6%2F1aaqBV7hDst%2BmfYLTC%2BueHYBjqkAUzd3oBaPa4ra4DoXWpcby2b75BSpHX4Thk%2BaTkRo4u2FrF%2FnMVzSd1o4dFSAzjIymFeqWFRJ%2BmC8isFKNCnDPcYrsExUoR4126Fgk67R2IeV1JUZw4uSjrqyi2RRGc1RZyhCICVelsZ44iRAc5%2Fwc51BFJCCxO9CgI2DvYZ0m8Wg9opffYVBT0vVC1j6JFI7RLtRGj1fGtWcNaMz9QfY9yBctS8&X-Amz-Signature=744765d5819740e873a68c501e9adcaa3cfd4cc25a54175f9356eeeb54130089&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
