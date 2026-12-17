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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VUQWL22G%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T145228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDREkk6zFTT1qqLfZskRUFYep9OJvoaOSpCDaoQxh6gzAIhAJfqNfVFdnXo1%2FTl%2F3i8ovpEcz9ERPE0lDhfdmkJIBwcKogECLX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igy22jhv%2B50I0tD1zQQq3AOQv70rAsXkVSpBlzC8DVNEpOBhZVqVsLdWpH6A94UVuV4sJfF%2F%2BSFlUJ9oaN0Oezi6Zz46qiyqlvIwlBCvpoZoBf4I7MOPEzDvF3CNNjG%2FMcGRSW%2FnfPQeAqGaVueZrVFSEWms3v3xc41dczn7bAFaZPsjKmQZ2pd72PL5FvOqcMeYGY6o4ii1KCldQUV%2BTUhUBsJGp1vbuj4ImVaBpZllNnirgCXRBwQA2%2BtUiNyCJj%2FN6HhKqfVr8LMko7yAmmqM9JO%2FeUSyY7tCPJMPHgaVnl94tZS1IoZwfuQiGXdv%2Fvjij1%2B8g2AbqzDwACvGxKJvJcYQFh%2BVopjQfwhoFdedYHzcVGUQoFDZFcPcoV3nzZdj9j308CJ7Gd5FQxkdlegfl3Y8q2%2BAUgNTCVsWPxxyX%2Fh2DU695IWV6SO7HjKjfZ%2ByKy%2BS9ZyXJdHHHsjj3gxwu4cvRDQ6L2ZhEExKEhovmEuW4b3zHkUODuJkNJon8qGq8AEiN1ZZrSgY2o%2BjHD86u0yuG9QOIkOcz0NZqZxuzHdieK%2BJqrNBI2NNSbQHubfH2WrLrDQIwvIP48paBZWbOa06z281aqlzMrfPuJMi6sfawiW9OME6NjtwDaiLJ1apG6x%2FTwEJNmahlzCCtY%2FZBjqkAVDReeHtZ6wSPjTDrHfwbWVAF5q%2BmfkVg8t54wTNyKBEvB4aCtXmABPUZtneD98Gk4rNT%2Fd2xzpJ98fDhlG9YrBwpweLMHlqlEix1gjQ4%2FnsOzwDGRna0YhRMGMWeGXfZxd78ku6ba7jWbkbz35Rtbl3%2BpygKK1n1yRuazLuyltM0fapPd45vsCVifG5PWbetSd%2FTjSrlBPQjJctSdKX3enPZgh0&X-Amz-Signature=82d0a7b14c0bc5f9405849067dc838d54bebe618f7f4f45b022937a6a4c2c7b5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ebd8352000e5c80f&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VUQWL22G%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T145228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDREkk6zFTT1qqLfZskRUFYep9OJvoaOSpCDaoQxh6gzAIhAJfqNfVFdnXo1%2FTl%2F3i8ovpEcz9ERPE0lDhfdmkJIBwcKogECLX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igy22jhv%2B50I0tD1zQQq3AOQv70rAsXkVSpBlzC8DVNEpOBhZVqVsLdWpH6A94UVuV4sJfF%2F%2BSFlUJ9oaN0Oezi6Zz46qiyqlvIwlBCvpoZoBf4I7MOPEzDvF3CNNjG%2FMcGRSW%2FnfPQeAqGaVueZrVFSEWms3v3xc41dczn7bAFaZPsjKmQZ2pd72PL5FvOqcMeYGY6o4ii1KCldQUV%2BTUhUBsJGp1vbuj4ImVaBpZllNnirgCXRBwQA2%2BtUiNyCJj%2FN6HhKqfVr8LMko7yAmmqM9JO%2FeUSyY7tCPJMPHgaVnl94tZS1IoZwfuQiGXdv%2Fvjij1%2B8g2AbqzDwACvGxKJvJcYQFh%2BVopjQfwhoFdedYHzcVGUQoFDZFcPcoV3nzZdj9j308CJ7Gd5FQxkdlegfl3Y8q2%2BAUgNTCVsWPxxyX%2Fh2DU695IWV6SO7HjKjfZ%2ByKy%2BS9ZyXJdHHHsjj3gxwu4cvRDQ6L2ZhEExKEhovmEuW4b3zHkUODuJkNJon8qGq8AEiN1ZZrSgY2o%2BjHD86u0yuG9QOIkOcz0NZqZxuzHdieK%2BJqrNBI2NNSbQHubfH2WrLrDQIwvIP48paBZWbOa06z281aqlzMrfPuJMi6sfawiW9OME6NjtwDaiLJ1apG6x%2FTwEJNmahlzCCtY%2FZBjqkAVDReeHtZ6wSPjTDrHfwbWVAF5q%2BmfkVg8t54wTNyKBEvB4aCtXmABPUZtneD98Gk4rNT%2Fd2xzpJ98fDhlG9YrBwpweLMHlqlEix1gjQ4%2FnsOzwDGRna0YhRMGMWeGXfZxd78ku6ba7jWbkbz35Rtbl3%2BpygKK1n1yRuazLuyltM0fapPd45vsCVifG5PWbetSd%2FTjSrlBPQjJctSdKX3enPZgh0&X-Amz-Signature=f60350ea7fdf8a76691ec7d4afdc6dcf059798940d799fc01c8848ca0e73dfb2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=012350c9af7fedfc&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VUQWL22G%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T145228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDREkk6zFTT1qqLfZskRUFYep9OJvoaOSpCDaoQxh6gzAIhAJfqNfVFdnXo1%2FTl%2F3i8ovpEcz9ERPE0lDhfdmkJIBwcKogECLX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igy22jhv%2B50I0tD1zQQq3AOQv70rAsXkVSpBlzC8DVNEpOBhZVqVsLdWpH6A94UVuV4sJfF%2F%2BSFlUJ9oaN0Oezi6Zz46qiyqlvIwlBCvpoZoBf4I7MOPEzDvF3CNNjG%2FMcGRSW%2FnfPQeAqGaVueZrVFSEWms3v3xc41dczn7bAFaZPsjKmQZ2pd72PL5FvOqcMeYGY6o4ii1KCldQUV%2BTUhUBsJGp1vbuj4ImVaBpZllNnirgCXRBwQA2%2BtUiNyCJj%2FN6HhKqfVr8LMko7yAmmqM9JO%2FeUSyY7tCPJMPHgaVnl94tZS1IoZwfuQiGXdv%2Fvjij1%2B8g2AbqzDwACvGxKJvJcYQFh%2BVopjQfwhoFdedYHzcVGUQoFDZFcPcoV3nzZdj9j308CJ7Gd5FQxkdlegfl3Y8q2%2BAUgNTCVsWPxxyX%2Fh2DU695IWV6SO7HjKjfZ%2ByKy%2BS9ZyXJdHHHsjj3gxwu4cvRDQ6L2ZhEExKEhovmEuW4b3zHkUODuJkNJon8qGq8AEiN1ZZrSgY2o%2BjHD86u0yuG9QOIkOcz0NZqZxuzHdieK%2BJqrNBI2NNSbQHubfH2WrLrDQIwvIP48paBZWbOa06z281aqlzMrfPuJMi6sfawiW9OME6NjtwDaiLJ1apG6x%2FTwEJNmahlzCCtY%2FZBjqkAVDReeHtZ6wSPjTDrHfwbWVAF5q%2BmfkVg8t54wTNyKBEvB4aCtXmABPUZtneD98Gk4rNT%2Fd2xzpJ98fDhlG9YrBwpweLMHlqlEix1gjQ4%2FnsOzwDGRna0YhRMGMWeGXfZxd78ku6ba7jWbkbz35Rtbl3%2BpygKK1n1yRuazLuyltM0fapPd45vsCVifG5PWbetSd%2FTjSrlBPQjJctSdKX3enPZgh0&X-Amz-Signature=f5ff9f2adf1aca935be661427ef593d782ff6ae3a20e4e399fa33e08b435ef28&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1a230e8d3c70322a&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662NOKYDMK%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T145228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICuf7ynx4obUibUgDv%2F%2BmzTqluDyQP1r37rZoktOK0ksAiAbwpHmc4wr4ZRVV41%2F2X7wOwVv8jY%2BbMi7FbXIAgZQKyqIBAi1%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMR7823cSsP8%2FuEj%2BgKtwDj9vMwj%2Fil%2Byn2hB1asR1%2BXDVNOBcqDmVtlcxztJd%2BTXIDpI%2FQAdWml7SCER9C2%2F29nIfMtj4JlaCeARQc3VGTmwRz0uus7xTi5VOBs8oF%2B3i62jDv5fXF%2BzVMtzLarMzjTpPDCRQCJd9%2BA2vD6wnIk9l6MBmPv49u5fdBzR84dGHS2AM%2F0CEe3p3%2Ftk%2BTldIBntG4LdYD9TWVHxtYpdbMLJj%2FNLQctHb0UwCBZQDt%2FsE%2B179hA8yyHgK4ryfS8SF6xAv8TlsQh6sVSv%2Bgaeuzxj8SGhlrjxFyQfxQPyKJ68FBaAm7eGeTXiR1w6NcCCfw0uAZWhLeYXn7%2BaAmYD5j0w4A7xnb%2BmKs%2BurUYDT0B%2FQaZPkf1cWk3sOR3uVwLm0aDuPknS58BSttclRWPyD9BgQNsFp3AiVM%2Fq4bKCfKq6bXS%2F2sP1JnXk0VI54fFv1rHCJWKxeU8GowjIJwq97uOC6YnQU9lBAeQ2P%2BX8AeC6wy99r2IX%2BRvOgSDUsE%2FiwQYkQMJ4x9otuSOL0NE%2FortiPW4aoygdk%2BGMlbzcChuBg3g%2BGqigzAQnzak1LdV5k6XSGW9z5eFIDMwsU8y0pjWuETnNRRcs5GbE7NRoESpGVr9aztXDYmqS5UFkwwraP2QY6pgHll1iy7HbYzGvjJJEw3gDa%2Fb%2Fp4BxbLnxD5TLY%2B9uZJn54ZPVXwHzOs%2FvR11681%2FKwbnEB3vS5g6eZxRXAL1pzJVAoFzG1%2F1NCEkEP1V7yYRt1BPeJVEQkIaKaPzfuHp0pTub43urUyUWj7Vft0YPd2crrZx2xGKw1JbIfGakc3Oj%2FNrZhJAKuHRrWJvWM%2FLqUIX8JzIVdjK%2FjYFtMm7cHjYD4Uip2&X-Amz-Signature=519e8a95422ec97b287f009c8f6db8e7382602073087dc7ec74a302e3454c2df&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7d2ef26f2f821892&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662NOKYDMK%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T145228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICuf7ynx4obUibUgDv%2F%2BmzTqluDyQP1r37rZoktOK0ksAiAbwpHmc4wr4ZRVV41%2F2X7wOwVv8jY%2BbMi7FbXIAgZQKyqIBAi1%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMR7823cSsP8%2FuEj%2BgKtwDj9vMwj%2Fil%2Byn2hB1asR1%2BXDVNOBcqDmVtlcxztJd%2BTXIDpI%2FQAdWml7SCER9C2%2F29nIfMtj4JlaCeARQc3VGTmwRz0uus7xTi5VOBs8oF%2B3i62jDv5fXF%2BzVMtzLarMzjTpPDCRQCJd9%2BA2vD6wnIk9l6MBmPv49u5fdBzR84dGHS2AM%2F0CEe3p3%2Ftk%2BTldIBntG4LdYD9TWVHxtYpdbMLJj%2FNLQctHb0UwCBZQDt%2FsE%2B179hA8yyHgK4ryfS8SF6xAv8TlsQh6sVSv%2Bgaeuzxj8SGhlrjxFyQfxQPyKJ68FBaAm7eGeTXiR1w6NcCCfw0uAZWhLeYXn7%2BaAmYD5j0w4A7xnb%2BmKs%2BurUYDT0B%2FQaZPkf1cWk3sOR3uVwLm0aDuPknS58BSttclRWPyD9BgQNsFp3AiVM%2Fq4bKCfKq6bXS%2F2sP1JnXk0VI54fFv1rHCJWKxeU8GowjIJwq97uOC6YnQU9lBAeQ2P%2BX8AeC6wy99r2IX%2BRvOgSDUsE%2FiwQYkQMJ4x9otuSOL0NE%2FortiPW4aoygdk%2BGMlbzcChuBg3g%2BGqigzAQnzak1LdV5k6XSGW9z5eFIDMwsU8y0pjWuETnNRRcs5GbE7NRoESpGVr9aztXDYmqS5UFkwwraP2QY6pgHll1iy7HbYzGvjJJEw3gDa%2Fb%2Fp4BxbLnxD5TLY%2B9uZJn54ZPVXwHzOs%2FvR11681%2FKwbnEB3vS5g6eZxRXAL1pzJVAoFzG1%2F1NCEkEP1V7yYRt1BPeJVEQkIaKaPzfuHp0pTub43urUyUWj7Vft0YPd2crrZx2xGKw1JbIfGakc3Oj%2FNrZhJAKuHRrWJvWM%2FLqUIX8JzIVdjK%2FjYFtMm7cHjYD4Uip2&X-Amz-Signature=704e2dcb44313c39df6f3e09b7a4da9405f479cd1419a0c8ddbaf896278b7a9c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fc65b6e80d2998de&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662NOKYDMK%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T145228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICuf7ynx4obUibUgDv%2F%2BmzTqluDyQP1r37rZoktOK0ksAiAbwpHmc4wr4ZRVV41%2F2X7wOwVv8jY%2BbMi7FbXIAgZQKyqIBAi1%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMR7823cSsP8%2FuEj%2BgKtwDj9vMwj%2Fil%2Byn2hB1asR1%2BXDVNOBcqDmVtlcxztJd%2BTXIDpI%2FQAdWml7SCER9C2%2F29nIfMtj4JlaCeARQc3VGTmwRz0uus7xTi5VOBs8oF%2B3i62jDv5fXF%2BzVMtzLarMzjTpPDCRQCJd9%2BA2vD6wnIk9l6MBmPv49u5fdBzR84dGHS2AM%2F0CEe3p3%2Ftk%2BTldIBntG4LdYD9TWVHxtYpdbMLJj%2FNLQctHb0UwCBZQDt%2FsE%2B179hA8yyHgK4ryfS8SF6xAv8TlsQh6sVSv%2Bgaeuzxj8SGhlrjxFyQfxQPyKJ68FBaAm7eGeTXiR1w6NcCCfw0uAZWhLeYXn7%2BaAmYD5j0w4A7xnb%2BmKs%2BurUYDT0B%2FQaZPkf1cWk3sOR3uVwLm0aDuPknS58BSttclRWPyD9BgQNsFp3AiVM%2Fq4bKCfKq6bXS%2F2sP1JnXk0VI54fFv1rHCJWKxeU8GowjIJwq97uOC6YnQU9lBAeQ2P%2BX8AeC6wy99r2IX%2BRvOgSDUsE%2FiwQYkQMJ4x9otuSOL0NE%2FortiPW4aoygdk%2BGMlbzcChuBg3g%2BGqigzAQnzak1LdV5k6XSGW9z5eFIDMwsU8y0pjWuETnNRRcs5GbE7NRoESpGVr9aztXDYmqS5UFkwwraP2QY6pgHll1iy7HbYzGvjJJEw3gDa%2Fb%2Fp4BxbLnxD5TLY%2B9uZJn54ZPVXwHzOs%2FvR11681%2FKwbnEB3vS5g6eZxRXAL1pzJVAoFzG1%2F1NCEkEP1V7yYRt1BPeJVEQkIaKaPzfuHp0pTub43urUyUWj7Vft0YPd2crrZx2xGKw1JbIfGakc3Oj%2FNrZhJAKuHRrWJvWM%2FLqUIX8JzIVdjK%2FjYFtMm7cHjYD4Uip2&X-Amz-Signature=1b465c9d5f968741866221a29043f369d6778ecdd64c3c67b2cf64479190b0f1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=472b9a6b3884e2d5&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662NOKYDMK%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T145228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICuf7ynx4obUibUgDv%2F%2BmzTqluDyQP1r37rZoktOK0ksAiAbwpHmc4wr4ZRVV41%2F2X7wOwVv8jY%2BbMi7FbXIAgZQKyqIBAi1%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMR7823cSsP8%2FuEj%2BgKtwDj9vMwj%2Fil%2Byn2hB1asR1%2BXDVNOBcqDmVtlcxztJd%2BTXIDpI%2FQAdWml7SCER9C2%2F29nIfMtj4JlaCeARQc3VGTmwRz0uus7xTi5VOBs8oF%2B3i62jDv5fXF%2BzVMtzLarMzjTpPDCRQCJd9%2BA2vD6wnIk9l6MBmPv49u5fdBzR84dGHS2AM%2F0CEe3p3%2Ftk%2BTldIBntG4LdYD9TWVHxtYpdbMLJj%2FNLQctHb0UwCBZQDt%2FsE%2B179hA8yyHgK4ryfS8SF6xAv8TlsQh6sVSv%2Bgaeuzxj8SGhlrjxFyQfxQPyKJ68FBaAm7eGeTXiR1w6NcCCfw0uAZWhLeYXn7%2BaAmYD5j0w4A7xnb%2BmKs%2BurUYDT0B%2FQaZPkf1cWk3sOR3uVwLm0aDuPknS58BSttclRWPyD9BgQNsFp3AiVM%2Fq4bKCfKq6bXS%2F2sP1JnXk0VI54fFv1rHCJWKxeU8GowjIJwq97uOC6YnQU9lBAeQ2P%2BX8AeC6wy99r2IX%2BRvOgSDUsE%2FiwQYkQMJ4x9otuSOL0NE%2FortiPW4aoygdk%2BGMlbzcChuBg3g%2BGqigzAQnzak1LdV5k6XSGW9z5eFIDMwsU8y0pjWuETnNRRcs5GbE7NRoESpGVr9aztXDYmqS5UFkwwraP2QY6pgHll1iy7HbYzGvjJJEw3gDa%2Fb%2Fp4BxbLnxD5TLY%2B9uZJn54ZPVXwHzOs%2FvR11681%2FKwbnEB3vS5g6eZxRXAL1pzJVAoFzG1%2F1NCEkEP1V7yYRt1BPeJVEQkIaKaPzfuHp0pTub43urUyUWj7Vft0YPd2crrZx2xGKw1JbIfGakc3Oj%2FNrZhJAKuHRrWJvWM%2FLqUIX8JzIVdjK%2FjYFtMm7cHjYD4Uip2&X-Amz-Signature=8bfdb8114d19f81376f44a42424212a8a01d64f307fd421b54171e30baa2b529&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=013c5e104d4996a3&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662WDIS67S%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T145229Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDXwiyqLtWzkSfVdnQttshdejqYrzlO%2ByL0Fh5ce%2FqkhQIgPIS4l2tlWA0PT%2FJ%2F9bEjviBM2q%2Bp4%2FPqxGLSndx0DzYqiAQItf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJbfzUwqk5zM5q%2FjpyrcA65MokWG5R2fCG3ENd%2B85qwVckcyFunm%2BXifJutO0UytNWWzI6GvFuwANECkBqGIlgS9rw7xHAl8UX4Oe5K6qRMxJvX8lnaKMg%2BXs52siExAAPK4%2Bvy3yvh%2BEV5Wkq5k6mqOF34ctNp4%2BRhSsYMm6GUYgC4rgRyWjgbGDI5zCQU1qs67NXGGRTb5rPc7TabtyZUBI4mZQ7K6Enq%2Fy7UMpyGIx2R5LctabCgRxPVBO1kqeV16Q9wfH%2Bde8xiLTEx%2BpvFfEwdUgBp4aUQsu97L%2FDi9fozq3QtrghQp9gdczAMnK0w36LM%2FU8GYmDlRM9bNZZqICbtSYe7hcl3%2BME3vSTWbWxUGqblLTrx76J9qZUpcv6rSGiFtQbjMnzyLEA0Z7Gx%2FwfcIZ1Blssu0uDyk5QleC9796U1WTTeeUbkl8OANB7iEcYxq92Lt72vglYP2NBLYMSwovUOyxNwFG5HvTPUjkfU3GPzEbPYVlixhvUMRPFZGV08SsF%2B8RQ%2FMqEA%2F6ULHBtU7GvqUzUnMacYLJDq9eGZcn2GGhNxfRn4d%2B4NMObC6n8tVwSSCRqtqUdLEy5VXl3ZzxcuhfJQ7PpVlQuhdGpnIL74cH1YrxArGg2z6kVftOLfN19Yd0z9eMPy1j9kGOqUBsGcnJZOtHXKD7b9eeh8uVUrNjtHIncSZ%2FW3TtZpcrhrQT5WBY8pLvvSq%2Bt9vTnA7sUsESfsfDtUWogJI40oK8Frl%2FUQoRIPz37sSKiUpvdGZBccYRS72VEBZblTHwI2E3wFO9pG9xItpEX0ri5Hn3n5OhvE3NlQQIlwpeLCb0keVdBeRn0j%2BGZkSroc%2FpVsCc4Td7M4F05Dw09ytZyj%2Fzd7FAl6f&X-Amz-Signature=6fcd726a99d5f189971efbf78496db4fd247ec64ac3415ceed244a85f233131b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2a478c2b43fbcd90&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46624AI2FFM%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T145229Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIF2Dcgd5V5ux1fD0ZL9tXW%2FVrh9%2FUdHQeWnhzAlFFXQtAiAYnD4vSk1Czc9%2Fc3CEhkvXGJq7NBkXo0nLRRdPHzcCmyqIBAi2%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMhvwIG6kX%2FRMLgdn7KtwDpd5OGIzKrDjbAn%2B5Tosjcv2iQwR09Lj6JFa1gOA04i8%2FfJSv5enhAQNFpT9ZGrgxZNsj2FCalFrlhkypNiBbWSl8tGfHogAlKyx3zllC9iFDoHtfJEWKoxiVYKPa%2BCYG%2BAFa6Db2QrVuTG8cCOUwPeYei42w6veZqwH8QzIVjJWDPjIAVmMAtbyFCKP7YOT%2FtbrH9qVxO9ax29hZ%2FRw2hxlzmPj8BpvQZFdFjhmiInHzgRFXkMO22UGKnl8CJER9hhnMXsZcI3x0bObj2TIIxzWf%2BhoVcu4ZKQMMLYHvg%2F9ks1WgIL%2BKCL%2BggCcUPSirFZrkmDD9%2FBCFXZJ1YuNR98lbftDWpRinu9%2BWNJSOsFHNT%2BFkbCoRFXmE5VO8Tc67jlq6urEM9su4fJqKJN9uvHnZlgvzLVClwrIfT4X5CqtVPiDoeFxEnjDQgPcXVi5x%2BqKhbOwSGv8ZBbdbcXLkQX04YINIJ3TeaT1%2F3nGKyc2D1QmEHIPIpoLOsoy2GnHxhptXy8fFb4C32p2FGLOi1OMQa81Gvc8ZlYlWnFz1Arz5%2FP8o56K%2Fl5%2BY1hK9M1aK2ECOS6lN9E7c6yglme2B8rcKdItFiFaL6MnM2PC%2BEWUS2RuHLGuzwwRKZgIw%2FbWP2QY6pgEZ6R4iuGLw20o08Ia%2B%2FgEKOQhOLd7pFqf39SdMQ9B6RPNuMMo%2Fo0buTIzGqF%2FQmkqopQZU2i090ZXyTzQ0QNFfLtj2lQ5QirwvV9EM%2BmUZrqwndpYBAjeT9%2FvvRN%2BqkEIifxDsC7NuHKrL9%2BRippcF6FL1GwYIaO%2FhxgJsIbQ7slUS6XTkBVzY30OMXY1wGb%2Fk3DE8jd1MgmPn210W8RBaQuj7Vjcw&X-Amz-Signature=4d6e27498d66cfbb29ccf21fd607a6e3e9ff960a5ef1634c1a432346309f9571&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=07258c41472c5fbb&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46624AI2FFM%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T145229Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIF2Dcgd5V5ux1fD0ZL9tXW%2FVrh9%2FUdHQeWnhzAlFFXQtAiAYnD4vSk1Czc9%2Fc3CEhkvXGJq7NBkXo0nLRRdPHzcCmyqIBAi2%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMhvwIG6kX%2FRMLgdn7KtwDpd5OGIzKrDjbAn%2B5Tosjcv2iQwR09Lj6JFa1gOA04i8%2FfJSv5enhAQNFpT9ZGrgxZNsj2FCalFrlhkypNiBbWSl8tGfHogAlKyx3zllC9iFDoHtfJEWKoxiVYKPa%2BCYG%2BAFa6Db2QrVuTG8cCOUwPeYei42w6veZqwH8QzIVjJWDPjIAVmMAtbyFCKP7YOT%2FtbrH9qVxO9ax29hZ%2FRw2hxlzmPj8BpvQZFdFjhmiInHzgRFXkMO22UGKnl8CJER9hhnMXsZcI3x0bObj2TIIxzWf%2BhoVcu4ZKQMMLYHvg%2F9ks1WgIL%2BKCL%2BggCcUPSirFZrkmDD9%2FBCFXZJ1YuNR98lbftDWpRinu9%2BWNJSOsFHNT%2BFkbCoRFXmE5VO8Tc67jlq6urEM9su4fJqKJN9uvHnZlgvzLVClwrIfT4X5CqtVPiDoeFxEnjDQgPcXVi5x%2BqKhbOwSGv8ZBbdbcXLkQX04YINIJ3TeaT1%2F3nGKyc2D1QmEHIPIpoLOsoy2GnHxhptXy8fFb4C32p2FGLOi1OMQa81Gvc8ZlYlWnFz1Arz5%2FP8o56K%2Fl5%2BY1hK9M1aK2ECOS6lN9E7c6yglme2B8rcKdItFiFaL6MnM2PC%2BEWUS2RuHLGuzwwRKZgIw%2FbWP2QY6pgEZ6R4iuGLw20o08Ia%2B%2FgEKOQhOLd7pFqf39SdMQ9B6RPNuMMo%2Fo0buTIzGqF%2FQmkqopQZU2i090ZXyTzQ0QNFfLtj2lQ5QirwvV9EM%2BmUZrqwndpYBAjeT9%2FvvRN%2BqkEIifxDsC7NuHKrL9%2BRippcF6FL1GwYIaO%2FhxgJsIbQ7slUS6XTkBVzY30OMXY1wGb%2Fk3DE8jd1MgmPn210W8RBaQuj7Vjcw&X-Amz-Signature=b9614aa6072e3114856eaa04765f325b330a6971d141abbeca16c4b155b5438c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=33fde2f7ff89e700&x-notion-source=api)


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
