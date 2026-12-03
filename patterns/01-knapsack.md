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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QYVODAUS%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T094941Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDBpHoSCi829BJBX%2BgjfEgBFRFk205hGNnjdLVMKvOpggIgHxmvtXwzybKKG9CyTmZUVY96RBmURcVMEqcyDmZoJEgq%2FwMIYhAAGgw2Mzc0MjMxODM4MDUiDGkX55fHFN1yPNwqPircAydpykPqsle0kbegh%2BnDV5Su6ZSny8KfzlERVyN8KCVQem0r%2F8adFmDYnTZk5D7SXW7zl9Rh%2B%2B4aw1yzCUBdtu4LhMiDGK9JpJTu%2FytrDJSLQ6reyJi5bCAiLU%2BGfWtWMAXEuiAdRm04WELhPsRFVX3MQxEUqCGSZM%2FftaxDLi6HgBxnE24iDD11hnzM7NzZTIwPqk2TWLRLtHRKvriqM1tFW9AIi9ohH0c7LA8Hbtl0RItK6J4vG5%2FjGfUaOp6IRDdO5dgc91sIZk6WqBSuwdCDRSU54oXJkpmbx%2BqNw0MNJPITm6arYnlWtRGF%2FJ0SRQKuq6pev9RpHPpTAMgBkd8j9sGslbzdP6yzT%2FaouUYo%2F5bGmd0YetPHN%2FAccodErAQHr0npdoJWD6GBWrx6qsM1d7wtmzW1L2rOqjGci8uZlyNm2%2FbYYZyiK%2BAjXD%2BiN0CKMLWqx2%2BRwhHnXJ76Aef0Ckxuj5KXSalpzDBVQdCjQPHtlGkQwGvACOYWFPNl1bqADxKuYCnSHFQGcb8Swtz3oddczCJX0wcFn4%2Bp1sv5mwVXHO9dItGMoAjvYMYkBzjZVuno7avJZez77IXd%2FOBtpw7kn7PgRJI0F29DKcMBTI1%2F%2Fv83Qha%2BRSFAMMHexNgGOqUB2gA3uEbPiVRiR%2B%2Bb8anZjoscfnu%2BNLt6mHXwtbORfT%2B4G8gEBdcqZE7DpdBeWZO79bhm1FnkqkZAWxjIi1q53h%2BPc3IFIOZ%2FHy3HtVGaH2lU7pCZ9RYUHqBTOgMXKn05f0LU7o9qY73o9iTYNR2rNZnjpQ3%2FjIbj3Qj%2BmPpXCoT%2F%2FOGahv%2FeyV56tSnQSfbrywzRt%2BmKk6z8NVqolmqRY70vGNZp&X-Amz-Signature=85a53ed0be409759aaeda8341942751c142fe5c32d05c938be40d6556c83991c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QYVODAUS%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T094941Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDBpHoSCi829BJBX%2BgjfEgBFRFk205hGNnjdLVMKvOpggIgHxmvtXwzybKKG9CyTmZUVY96RBmURcVMEqcyDmZoJEgq%2FwMIYhAAGgw2Mzc0MjMxODM4MDUiDGkX55fHFN1yPNwqPircAydpykPqsle0kbegh%2BnDV5Su6ZSny8KfzlERVyN8KCVQem0r%2F8adFmDYnTZk5D7SXW7zl9Rh%2B%2B4aw1yzCUBdtu4LhMiDGK9JpJTu%2FytrDJSLQ6reyJi5bCAiLU%2BGfWtWMAXEuiAdRm04WELhPsRFVX3MQxEUqCGSZM%2FftaxDLi6HgBxnE24iDD11hnzM7NzZTIwPqk2TWLRLtHRKvriqM1tFW9AIi9ohH0c7LA8Hbtl0RItK6J4vG5%2FjGfUaOp6IRDdO5dgc91sIZk6WqBSuwdCDRSU54oXJkpmbx%2BqNw0MNJPITm6arYnlWtRGF%2FJ0SRQKuq6pev9RpHPpTAMgBkd8j9sGslbzdP6yzT%2FaouUYo%2F5bGmd0YetPHN%2FAccodErAQHr0npdoJWD6GBWrx6qsM1d7wtmzW1L2rOqjGci8uZlyNm2%2FbYYZyiK%2BAjXD%2BiN0CKMLWqx2%2BRwhHnXJ76Aef0Ckxuj5KXSalpzDBVQdCjQPHtlGkQwGvACOYWFPNl1bqADxKuYCnSHFQGcb8Swtz3oddczCJX0wcFn4%2Bp1sv5mwVXHO9dItGMoAjvYMYkBzjZVuno7avJZez77IXd%2FOBtpw7kn7PgRJI0F29DKcMBTI1%2F%2Fv83Qha%2BRSFAMMHexNgGOqUB2gA3uEbPiVRiR%2B%2Bb8anZjoscfnu%2BNLt6mHXwtbORfT%2B4G8gEBdcqZE7DpdBeWZO79bhm1FnkqkZAWxjIi1q53h%2BPc3IFIOZ%2FHy3HtVGaH2lU7pCZ9RYUHqBTOgMXKn05f0LU7o9qY73o9iTYNR2rNZnjpQ3%2FjIbj3Qj%2BmPpXCoT%2F%2FOGahv%2FeyV56tSnQSfbrywzRt%2BmKk6z8NVqolmqRY70vGNZp&X-Amz-Signature=6c51dae8d830acaa88febc6fbf741e7a669ea50b7a7423f1639c44315c04f218&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QYVODAUS%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T094941Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDBpHoSCi829BJBX%2BgjfEgBFRFk205hGNnjdLVMKvOpggIgHxmvtXwzybKKG9CyTmZUVY96RBmURcVMEqcyDmZoJEgq%2FwMIYhAAGgw2Mzc0MjMxODM4MDUiDGkX55fHFN1yPNwqPircAydpykPqsle0kbegh%2BnDV5Su6ZSny8KfzlERVyN8KCVQem0r%2F8adFmDYnTZk5D7SXW7zl9Rh%2B%2B4aw1yzCUBdtu4LhMiDGK9JpJTu%2FytrDJSLQ6reyJi5bCAiLU%2BGfWtWMAXEuiAdRm04WELhPsRFVX3MQxEUqCGSZM%2FftaxDLi6HgBxnE24iDD11hnzM7NzZTIwPqk2TWLRLtHRKvriqM1tFW9AIi9ohH0c7LA8Hbtl0RItK6J4vG5%2FjGfUaOp6IRDdO5dgc91sIZk6WqBSuwdCDRSU54oXJkpmbx%2BqNw0MNJPITm6arYnlWtRGF%2FJ0SRQKuq6pev9RpHPpTAMgBkd8j9sGslbzdP6yzT%2FaouUYo%2F5bGmd0YetPHN%2FAccodErAQHr0npdoJWD6GBWrx6qsM1d7wtmzW1L2rOqjGci8uZlyNm2%2FbYYZyiK%2BAjXD%2BiN0CKMLWqx2%2BRwhHnXJ76Aef0Ckxuj5KXSalpzDBVQdCjQPHtlGkQwGvACOYWFPNl1bqADxKuYCnSHFQGcb8Swtz3oddczCJX0wcFn4%2Bp1sv5mwVXHO9dItGMoAjvYMYkBzjZVuno7avJZez77IXd%2FOBtpw7kn7PgRJI0F29DKcMBTI1%2F%2Fv83Qha%2BRSFAMMHexNgGOqUB2gA3uEbPiVRiR%2B%2Bb8anZjoscfnu%2BNLt6mHXwtbORfT%2B4G8gEBdcqZE7DpdBeWZO79bhm1FnkqkZAWxjIi1q53h%2BPc3IFIOZ%2FHy3HtVGaH2lU7pCZ9RYUHqBTOgMXKn05f0LU7o9qY73o9iTYNR2rNZnjpQ3%2FjIbj3Qj%2BmPpXCoT%2F%2FOGahv%2FeyV56tSnQSfbrywzRt%2BmKk6z8NVqolmqRY70vGNZp&X-Amz-Signature=6112c8e97821e87a74e867b27efbf973f2d5e4b4f1599e3a244510237afa9a82&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665LRQQ5XB%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T094941Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCTkq4JD%2BAnIzz9MecjaUFErNC5RV43XAub1iS0BnIbPAIgN8TJJ9%2BGpBvFmXl8LuafTBLLnnFAIGCUzE6aitPzwmAq%2FwMIYhAAGgw2Mzc0MjMxODM4MDUiDG%2BI2QBFJINji716JircA19hkw%2F%2B%2FGETDgtgvFx5CtI9dSMDBBqmlfIFlnf%2BNTtT6xqgZQr4784J%2F2Gri29SN49%2BjMJOOq%2FD%2FY%2FrNdq6FhxgQ%2FG8Yjm%2Fu27Aevk5wVUVeilv2nAem37xi3%2BZLbRaMFoB7Cslt6npU9vZBsqaFw7bDsdiKtatTLsqIc8TkSze7w%2BukcZeC44K5ca5wUdIv%2BFsZZPgyKFwJs6NH40PIPKBflB1zh%2BV9uI5gKm%2BILWUy7zQS2VkeEzZgkDwabpws6Bu9rn3mQLutSRcw%2FL1ODQrLzXBMd1pJUQH6l3wTouEUVl0TwwSxUSpotrwZgTAOpK4EqNLg7e15vc7ce7vonO8J53jm3PvR1vNGNw5H4%2FOIFRrw5WU3VV3zVDCQzJRn3scoH3SVTdeLE7%2F0m7RmrGhEBsXqZsmnMsM6If8n1SRGNC4gWV0aA1B6u%2FEOUtgNglbUuyrIU3u0B7sxSeOpSfShw6BZhs6E5PFHcFC2I731lHObGBvTQswL9DIL6apASKXBswsEsES%2BI8TZEiMYCmTRsq8UnOCpvkmCKGWt7iu9SnDVayY4N6OAZUPEdlHeN5FIlhUDg9aSoB%2BHx85C3buk6gDinT2HijGPmTNjV8%2Bngng8o3SIQxK8ZylMNbcxNgGOqUBRznU1RQrrcl8FhjWWDFtiy3HlKtOcUyn1yOPICRRNFMxsddiceXkJHqGPSsn17FmEKqu56DM46eM7jcTRVqYMz3VLjH5%2Fn99xd1D6K%2Fpt0gHtaqk5ofrI4OTLROTDK3ykZpjlW08PmX5y4XXzrjAbFMMct8huSYqBYXVvfPsk%2FgNvSP0GS0e7DhAOEcy920ygpnl7AK3Dbss195vVfB5wmm7aY%2BL&X-Amz-Signature=6a45e2381128db39385b3f058533cd74ead28bf5ff0d2135682bd2050bbf5507&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665LRQQ5XB%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T094941Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCTkq4JD%2BAnIzz9MecjaUFErNC5RV43XAub1iS0BnIbPAIgN8TJJ9%2BGpBvFmXl8LuafTBLLnnFAIGCUzE6aitPzwmAq%2FwMIYhAAGgw2Mzc0MjMxODM4MDUiDG%2BI2QBFJINji716JircA19hkw%2F%2B%2FGETDgtgvFx5CtI9dSMDBBqmlfIFlnf%2BNTtT6xqgZQr4784J%2F2Gri29SN49%2BjMJOOq%2FD%2FY%2FrNdq6FhxgQ%2FG8Yjm%2Fu27Aevk5wVUVeilv2nAem37xi3%2BZLbRaMFoB7Cslt6npU9vZBsqaFw7bDsdiKtatTLsqIc8TkSze7w%2BukcZeC44K5ca5wUdIv%2BFsZZPgyKFwJs6NH40PIPKBflB1zh%2BV9uI5gKm%2BILWUy7zQS2VkeEzZgkDwabpws6Bu9rn3mQLutSRcw%2FL1ODQrLzXBMd1pJUQH6l3wTouEUVl0TwwSxUSpotrwZgTAOpK4EqNLg7e15vc7ce7vonO8J53jm3PvR1vNGNw5H4%2FOIFRrw5WU3VV3zVDCQzJRn3scoH3SVTdeLE7%2F0m7RmrGhEBsXqZsmnMsM6If8n1SRGNC4gWV0aA1B6u%2FEOUtgNglbUuyrIU3u0B7sxSeOpSfShw6BZhs6E5PFHcFC2I731lHObGBvTQswL9DIL6apASKXBswsEsES%2BI8TZEiMYCmTRsq8UnOCpvkmCKGWt7iu9SnDVayY4N6OAZUPEdlHeN5FIlhUDg9aSoB%2BHx85C3buk6gDinT2HijGPmTNjV8%2Bngng8o3SIQxK8ZylMNbcxNgGOqUBRznU1RQrrcl8FhjWWDFtiy3HlKtOcUyn1yOPICRRNFMxsddiceXkJHqGPSsn17FmEKqu56DM46eM7jcTRVqYMz3VLjH5%2Fn99xd1D6K%2Fpt0gHtaqk5ofrI4OTLROTDK3ykZpjlW08PmX5y4XXzrjAbFMMct8huSYqBYXVvfPsk%2FgNvSP0GS0e7DhAOEcy920ygpnl7AK3Dbss195vVfB5wmm7aY%2BL&X-Amz-Signature=8d7c888a8f426f85bc219a70d82e2b37460e4938681a8d7cf4728a7880d6ea77&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665LRQQ5XB%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T094941Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCTkq4JD%2BAnIzz9MecjaUFErNC5RV43XAub1iS0BnIbPAIgN8TJJ9%2BGpBvFmXl8LuafTBLLnnFAIGCUzE6aitPzwmAq%2FwMIYhAAGgw2Mzc0MjMxODM4MDUiDG%2BI2QBFJINji716JircA19hkw%2F%2B%2FGETDgtgvFx5CtI9dSMDBBqmlfIFlnf%2BNTtT6xqgZQr4784J%2F2Gri29SN49%2BjMJOOq%2FD%2FY%2FrNdq6FhxgQ%2FG8Yjm%2Fu27Aevk5wVUVeilv2nAem37xi3%2BZLbRaMFoB7Cslt6npU9vZBsqaFw7bDsdiKtatTLsqIc8TkSze7w%2BukcZeC44K5ca5wUdIv%2BFsZZPgyKFwJs6NH40PIPKBflB1zh%2BV9uI5gKm%2BILWUy7zQS2VkeEzZgkDwabpws6Bu9rn3mQLutSRcw%2FL1ODQrLzXBMd1pJUQH6l3wTouEUVl0TwwSxUSpotrwZgTAOpK4EqNLg7e15vc7ce7vonO8J53jm3PvR1vNGNw5H4%2FOIFRrw5WU3VV3zVDCQzJRn3scoH3SVTdeLE7%2F0m7RmrGhEBsXqZsmnMsM6If8n1SRGNC4gWV0aA1B6u%2FEOUtgNglbUuyrIU3u0B7sxSeOpSfShw6BZhs6E5PFHcFC2I731lHObGBvTQswL9DIL6apASKXBswsEsES%2BI8TZEiMYCmTRsq8UnOCpvkmCKGWt7iu9SnDVayY4N6OAZUPEdlHeN5FIlhUDg9aSoB%2BHx85C3buk6gDinT2HijGPmTNjV8%2Bngng8o3SIQxK8ZylMNbcxNgGOqUBRznU1RQrrcl8FhjWWDFtiy3HlKtOcUyn1yOPICRRNFMxsddiceXkJHqGPSsn17FmEKqu56DM46eM7jcTRVqYMz3VLjH5%2Fn99xd1D6K%2Fpt0gHtaqk5ofrI4OTLROTDK3ykZpjlW08PmX5y4XXzrjAbFMMct8huSYqBYXVvfPsk%2FgNvSP0GS0e7DhAOEcy920ygpnl7AK3Dbss195vVfB5wmm7aY%2BL&X-Amz-Signature=b447649d2cb47646f90892d92cff10f15e992f34dff18d7c8e3b80c2db8023fd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665LRQQ5XB%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T094941Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCTkq4JD%2BAnIzz9MecjaUFErNC5RV43XAub1iS0BnIbPAIgN8TJJ9%2BGpBvFmXl8LuafTBLLnnFAIGCUzE6aitPzwmAq%2FwMIYhAAGgw2Mzc0MjMxODM4MDUiDG%2BI2QBFJINji716JircA19hkw%2F%2B%2FGETDgtgvFx5CtI9dSMDBBqmlfIFlnf%2BNTtT6xqgZQr4784J%2F2Gri29SN49%2BjMJOOq%2FD%2FY%2FrNdq6FhxgQ%2FG8Yjm%2Fu27Aevk5wVUVeilv2nAem37xi3%2BZLbRaMFoB7Cslt6npU9vZBsqaFw7bDsdiKtatTLsqIc8TkSze7w%2BukcZeC44K5ca5wUdIv%2BFsZZPgyKFwJs6NH40PIPKBflB1zh%2BV9uI5gKm%2BILWUy7zQS2VkeEzZgkDwabpws6Bu9rn3mQLutSRcw%2FL1ODQrLzXBMd1pJUQH6l3wTouEUVl0TwwSxUSpotrwZgTAOpK4EqNLg7e15vc7ce7vonO8J53jm3PvR1vNGNw5H4%2FOIFRrw5WU3VV3zVDCQzJRn3scoH3SVTdeLE7%2F0m7RmrGhEBsXqZsmnMsM6If8n1SRGNC4gWV0aA1B6u%2FEOUtgNglbUuyrIU3u0B7sxSeOpSfShw6BZhs6E5PFHcFC2I731lHObGBvTQswL9DIL6apASKXBswsEsES%2BI8TZEiMYCmTRsq8UnOCpvkmCKGWt7iu9SnDVayY4N6OAZUPEdlHeN5FIlhUDg9aSoB%2BHx85C3buk6gDinT2HijGPmTNjV8%2Bngng8o3SIQxK8ZylMNbcxNgGOqUBRznU1RQrrcl8FhjWWDFtiy3HlKtOcUyn1yOPICRRNFMxsddiceXkJHqGPSsn17FmEKqu56DM46eM7jcTRVqYMz3VLjH5%2Fn99xd1D6K%2Fpt0gHtaqk5ofrI4OTLROTDK3ykZpjlW08PmX5y4XXzrjAbFMMct8huSYqBYXVvfPsk%2FgNvSP0GS0e7DhAOEcy920ygpnl7AK3Dbss195vVfB5wmm7aY%2BL&X-Amz-Signature=542614bef2ad211ee4b4c1540472d0deaf4c211a1c39a5e00c8b55d5fb66d4f5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662IMDFS3X%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T094942Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDDOM%2F75GpExt4VX%2FdQyydi6m8rCEBZMNy7HotcViuKzwIgXvsomP2HqtcjjNeG35CMdOkPPgeLhMBAju1IDLmMV7oq%2FwMIYhAAGgw2Mzc0MjMxODM4MDUiDJQnZzhtRKyW7VbiUSrcAxxkMeJeHE65FnsiVu6n21VXryWDmcWsHzNDvT%2FpQHR8lDpxMcxRAbDhvK42SlcyLjN0dILgd%2FBd%2F2cbuOLVzBSkfy8DCPx8Fha1%2Ftz037OKHtyxsrELsAksde93PMXUQ6JhsU0mqMLLr2bg6S2%2BZ6qNwHxZx5yfmOT4Cz0VQs5Ic7GTvI0YbfIbppPHjhrrbW6L9NS9aeCKPoVFRsG7YaKYO8pdNgedNZEeYs%2BwIYMHKWVG59XrHSWaqJ0Ep92fPbNo%2Blby%2FcghoZkEMAtLUMz7tMEZ%2FbAbzQd%2FedlfINIHzMRb69Bbzwy5nUjVoF6vahejEXIHZN%2Fy0WdZ9WRIueicKLRyzbhc0t5VRUxarkJrNdCyjOqDUX0jpsuj1Z97ZO1DEkJbJdZlbh1cSAIhXFsGUcNGH5y8ZMGrw5GfF5EHsGUKc2ga%2B6%2FMg%2B2dNhIqDOse50KeZbxH9lUg%2Ba11VO%2BFTtA7hoFX3s4L3HBtVSgaSmC13pVA1JJWLgBe1i%2FFHpOxQ7hctBK6%2Fdctbt9H5Ek3%2BP%2FeM2KaellC2%2BDKLnYofk36W2jdSK4XR%2FPnGbsGbrA80QE%2F928pNmvMDmBqYfz%2Fwz84I0ovoYbBCJN60JUHZBnTUW3faJHkTkM0MILfxNgGOqUBpheGQcwrz4FKZ66uzNEZRmMmigI1MQq3rF9pn5nIYUGAcKgoLGf3WECB1bi7nVOAtZ36seLBNHM816zNQkeJ%2Bwu8%2BxfT8G06doAQdIp0EptewDyaKXx2COYbOryRzDmeAgzw8Qlhb%2BzGf6rCnBwsYrcs06%2BLErvKKBWZX4jY2gxPsS6TvKq0qWNyxmm3Z7Zg1AjiHreazsZK%2F0TLXV6%2FGHnltfj9&X-Amz-Signature=8f0c892b561e28ccb1b07d2fa9af2044a203f2d4295f1966cca8bc9f428870ae&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y2PJ7YJN%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T094942Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAbHd9cbB3by%2Fsq7oAfBuBb9QzbUQ8ho7y7Q2whUUCv8AiEAoBFxxKQsyyDW%2Fx9VM02MRlLKJGFAPIO%2FC4uahtiXN9gq%2FwMIYhAAGgw2Mzc0MjMxODM4MDUiDNraoIfw2Se0W8U4nSrcAyRt%2F2NMUHuu%2BWxuoNxh3sX1sApslGFmpQTqFLcHfRMdz5aTmFV40wTPWwjWKur28n56NubC8wLgCdM4lsMTy5LY%2FXehk4D6jKCqsfE4q5DlU9HZbkLF0FN3CAgS7gwMnhOjQEWlB3cvquQq43uoBn4D8MV1KA4FwjYxFdAR53kKBDG7i23ggxHqFr241Xeva1JFzBiy%2BGxQ4ehfOU4HtSRuXYiBs1YvsxYxBPP%2Fo90CD7AMCtgcV3YL9qxBS%2BDBDIEoSDCl5IpErFQQlcpuerLkre2kfUrUCeej%2B49ciWUTli3bcItk2WCQjkyPo09tdNn4583rRg3iyuU6%2BuwCDlcfs0LfTmQndHtZ4g9gjwxqvP2tBmblZYLcsRKbQXbhXaXqJ3jo2SuWfht%2BHEdeBU0XWfwgeY31oLG5AJuTUcBLtqOKxHu%2Fs5mLXV4zHHXeTKHrewBxfOFqwi4okGtjx5zwuH745nhjP98prU6IP96gzpsk3mjvcqdFDGOoke5W8TzEpAASb5%2F9O2rGDCLMHbV5PvEELHikntNfzZP0FwL0893f4KQYCoXDXLpyUqSmNd6GKZT9Mp9UZtXX%2F6FSM67a1m%2BF2hspVuOvEV3lfwf%2BdASaCwEUgmTjS5WNMKTexNgGOqUB6zSvP5bpA0AuvsK1dVZL1akmGqHCSTHswXCPYI1lyqCHBXs5BRdoR%2BD1d36vfcXLhimiaGp6yC6vrCoVCXNlZOhJu1qf0WTqk2N2HoEyF2mXX1V3oy1VVO7arsAKLu5A5WmftkhEVHUyG0YuibbrUG3%2FTr4wKowwN0fcfo%2FnB5J5DwnkQ8z3WLCkzKzmZB%2BK%2Fc1%2FpXhbCOhvz2kIDhdiL0U%2Fdrbf&X-Amz-Signature=01cdc4f84a8c30d18d01c8955d849f6ccd4f8262c7d8a334bc98a5a3c63f3652&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y2PJ7YJN%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T094942Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAbHd9cbB3by%2Fsq7oAfBuBb9QzbUQ8ho7y7Q2whUUCv8AiEAoBFxxKQsyyDW%2Fx9VM02MRlLKJGFAPIO%2FC4uahtiXN9gq%2FwMIYhAAGgw2Mzc0MjMxODM4MDUiDNraoIfw2Se0W8U4nSrcAyRt%2F2NMUHuu%2BWxuoNxh3sX1sApslGFmpQTqFLcHfRMdz5aTmFV40wTPWwjWKur28n56NubC8wLgCdM4lsMTy5LY%2FXehk4D6jKCqsfE4q5DlU9HZbkLF0FN3CAgS7gwMnhOjQEWlB3cvquQq43uoBn4D8MV1KA4FwjYxFdAR53kKBDG7i23ggxHqFr241Xeva1JFzBiy%2BGxQ4ehfOU4HtSRuXYiBs1YvsxYxBPP%2Fo90CD7AMCtgcV3YL9qxBS%2BDBDIEoSDCl5IpErFQQlcpuerLkre2kfUrUCeej%2B49ciWUTli3bcItk2WCQjkyPo09tdNn4583rRg3iyuU6%2BuwCDlcfs0LfTmQndHtZ4g9gjwxqvP2tBmblZYLcsRKbQXbhXaXqJ3jo2SuWfht%2BHEdeBU0XWfwgeY31oLG5AJuTUcBLtqOKxHu%2Fs5mLXV4zHHXeTKHrewBxfOFqwi4okGtjx5zwuH745nhjP98prU6IP96gzpsk3mjvcqdFDGOoke5W8TzEpAASb5%2F9O2rGDCLMHbV5PvEELHikntNfzZP0FwL0893f4KQYCoXDXLpyUqSmNd6GKZT9Mp9UZtXX%2F6FSM67a1m%2BF2hspVuOvEV3lfwf%2BdASaCwEUgmTjS5WNMKTexNgGOqUB6zSvP5bpA0AuvsK1dVZL1akmGqHCSTHswXCPYI1lyqCHBXs5BRdoR%2BD1d36vfcXLhimiaGp6yC6vrCoVCXNlZOhJu1qf0WTqk2N2HoEyF2mXX1V3oy1VVO7arsAKLu5A5WmftkhEVHUyG0YuibbrUG3%2FTr4wKowwN0fcfo%2FnB5J5DwnkQ8z3WLCkzKzmZB%2BK%2Fc1%2FpXhbCOhvz2kIDhdiL0U%2Fdrbf&X-Amz-Signature=f03f83af68aef608df8c1aa03adfadae94d4b101f7a7ab1208b16cf1dd84898a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
