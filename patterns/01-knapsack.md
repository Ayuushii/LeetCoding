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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466763FCEOS%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T230521Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJGMEQCIG4rb61nCw4JDe1QCLJ7X%2BdP6LIu6zWU5POwxtcUxI9IAiA3RH49B4h8tjmxXl1H8XdjOivp5u0B5ogAy%2FtqtTQPNSqIBAj%2B%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMt7LIJggSRfIiNNTZKtwDisHMcqubzC9xmYaLNQOr5CZ%2F9TMDi3Elrh3VlQ8q00mWJGb5K2oPse76J7EEWj6q%2BeED1wI9YBjEwmfThUrQwkH%2Bn6xP50t0h9IYD9iEy2pyUTn1WOJbiFAAEoviSk1ds2U8dPhECIFXc1xDHJoVdWv4cepllnNF4EmbgYc1XwDP7wHKZAbIOj1%2F7rEzVc5OCw9WWm99UUIS1avRi%2BwEgOjMDdh1bei6Vap70ID632rTfZ3hNHai2%2BF4x8Q2FhNl5dUzTcmWlKB3Qsi8JsozDgVKqKG22YX3y8lGh6oiC8gBNNoLjPExUYjtc4U8WP7WMBbomQV9TgnvTCvk5HMPCZ2Q%2F0JcDwXjn5UUXIg1A8zUAgD2Xv2GmtnRq%2Bas5TcCyyO376uLxG3YQ%2BSM3JWGLcuVt%2FT1XGcDG%2FxRozKm3vXBsXt3m8bJSgg3LP4BM9zBGif1R3%2BUjEJ2L8xx3FhtSFPLxdZA3%2BIVcd4zvvBy35h1ejMJT1fBpXkz1n5iq88viIihajqxSONBBKv0qqYt66WHRAWi5bJ853fs%2FmTvLzaWGpIjWrLksv7henuqRLY01b%2F2TeLGK38bXXll%2BDTBwfsWX%2FawSlj9nyoYH3NEHny572qAyURI4Cwg62sw%2F6Xn2AY6pgFI3gjCnDnpKgKgLdd%2BYm59zST24nADWXMrUyPMhIKnI%2BD3W1l%2BikblkyRyPTjBVRU1I4wFE6MmFcZOZCWnGEujA6uRMAPbHkfOiMIg8Ea59f4%2ByZNV2SIvw%2Fm10bQtpqk7RhcqyjbZipJjlgcPdEW3OrEyJBS3HYbVC7aN0xwrvp2zAj5DNXhE%2Fc1OeLBxskFOG%2FIVCFymJJvjtKfBIeKegzuvO%2B1U&X-Amz-Signature=f9900bc1998568c1a9cc4fe84e3c5739c446f24afef46560d4fa2dc21102584c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466763FCEOS%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T230521Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJGMEQCIG4rb61nCw4JDe1QCLJ7X%2BdP6LIu6zWU5POwxtcUxI9IAiA3RH49B4h8tjmxXl1H8XdjOivp5u0B5ogAy%2FtqtTQPNSqIBAj%2B%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMt7LIJggSRfIiNNTZKtwDisHMcqubzC9xmYaLNQOr5CZ%2F9TMDi3Elrh3VlQ8q00mWJGb5K2oPse76J7EEWj6q%2BeED1wI9YBjEwmfThUrQwkH%2Bn6xP50t0h9IYD9iEy2pyUTn1WOJbiFAAEoviSk1ds2U8dPhECIFXc1xDHJoVdWv4cepllnNF4EmbgYc1XwDP7wHKZAbIOj1%2F7rEzVc5OCw9WWm99UUIS1avRi%2BwEgOjMDdh1bei6Vap70ID632rTfZ3hNHai2%2BF4x8Q2FhNl5dUzTcmWlKB3Qsi8JsozDgVKqKG22YX3y8lGh6oiC8gBNNoLjPExUYjtc4U8WP7WMBbomQV9TgnvTCvk5HMPCZ2Q%2F0JcDwXjn5UUXIg1A8zUAgD2Xv2GmtnRq%2Bas5TcCyyO376uLxG3YQ%2BSM3JWGLcuVt%2FT1XGcDG%2FxRozKm3vXBsXt3m8bJSgg3LP4BM9zBGif1R3%2BUjEJ2L8xx3FhtSFPLxdZA3%2BIVcd4zvvBy35h1ejMJT1fBpXkz1n5iq88viIihajqxSONBBKv0qqYt66WHRAWi5bJ853fs%2FmTvLzaWGpIjWrLksv7henuqRLY01b%2F2TeLGK38bXXll%2BDTBwfsWX%2FawSlj9nyoYH3NEHny572qAyURI4Cwg62sw%2F6Xn2AY6pgFI3gjCnDnpKgKgLdd%2BYm59zST24nADWXMrUyPMhIKnI%2BD3W1l%2BikblkyRyPTjBVRU1I4wFE6MmFcZOZCWnGEujA6uRMAPbHkfOiMIg8Ea59f4%2ByZNV2SIvw%2Fm10bQtpqk7RhcqyjbZipJjlgcPdEW3OrEyJBS3HYbVC7aN0xwrvp2zAj5DNXhE%2Fc1OeLBxskFOG%2FIVCFymJJvjtKfBIeKegzuvO%2B1U&X-Amz-Signature=a769ee90e2a4e0d54626a9076e03c0a423621a8b5aa7ae20e87dfcbfeaa11090&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466763FCEOS%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T230521Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJGMEQCIG4rb61nCw4JDe1QCLJ7X%2BdP6LIu6zWU5POwxtcUxI9IAiA3RH49B4h8tjmxXl1H8XdjOivp5u0B5ogAy%2FtqtTQPNSqIBAj%2B%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMt7LIJggSRfIiNNTZKtwDisHMcqubzC9xmYaLNQOr5CZ%2F9TMDi3Elrh3VlQ8q00mWJGb5K2oPse76J7EEWj6q%2BeED1wI9YBjEwmfThUrQwkH%2Bn6xP50t0h9IYD9iEy2pyUTn1WOJbiFAAEoviSk1ds2U8dPhECIFXc1xDHJoVdWv4cepllnNF4EmbgYc1XwDP7wHKZAbIOj1%2F7rEzVc5OCw9WWm99UUIS1avRi%2BwEgOjMDdh1bei6Vap70ID632rTfZ3hNHai2%2BF4x8Q2FhNl5dUzTcmWlKB3Qsi8JsozDgVKqKG22YX3y8lGh6oiC8gBNNoLjPExUYjtc4U8WP7WMBbomQV9TgnvTCvk5HMPCZ2Q%2F0JcDwXjn5UUXIg1A8zUAgD2Xv2GmtnRq%2Bas5TcCyyO376uLxG3YQ%2BSM3JWGLcuVt%2FT1XGcDG%2FxRozKm3vXBsXt3m8bJSgg3LP4BM9zBGif1R3%2BUjEJ2L8xx3FhtSFPLxdZA3%2BIVcd4zvvBy35h1ejMJT1fBpXkz1n5iq88viIihajqxSONBBKv0qqYt66WHRAWi5bJ853fs%2FmTvLzaWGpIjWrLksv7henuqRLY01b%2F2TeLGK38bXXll%2BDTBwfsWX%2FawSlj9nyoYH3NEHny572qAyURI4Cwg62sw%2F6Xn2AY6pgFI3gjCnDnpKgKgLdd%2BYm59zST24nADWXMrUyPMhIKnI%2BD3W1l%2BikblkyRyPTjBVRU1I4wFE6MmFcZOZCWnGEujA6uRMAPbHkfOiMIg8Ea59f4%2ByZNV2SIvw%2Fm10bQtpqk7RhcqyjbZipJjlgcPdEW3OrEyJBS3HYbVC7aN0xwrvp2zAj5DNXhE%2Fc1OeLBxskFOG%2FIVCFymJJvjtKfBIeKegzuvO%2B1U&X-Amz-Signature=d30244120454981f79f816da3a0f669c99e4d3a6a50cf9d64c0313e70b78d6ee&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652ZCHEB4%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T230521Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJIMEYCIQCklU97KBMvwVBo0RJuFknhqgioF%2BqhbcfQeLdTgIaQAwIhAI2KYjQ4k3jmA9lUeo7UXe6pnn%2F9u3x3Gnhk9lzOC8c2KogECP7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxbpDm72YvtppDwUbIq3AORNSGqEwMljiSDfqZT7dMOOjNtlzwneq6wzR4uI59rbtlx0hnPH3YvntfYWQuOO5S%2BWddzJZNha0KjVUfg7yrvCyb9PutCaVIabGFT3oOr9HdwsSvCXzJRusmqAgKoWE7%2Bd4GM5j%2B1gGnbeAiQMTcKhqAYav043ITiAr4ik9HGfgidE6rx6p88qSr%2BkP%2BVWQWVyhSUpgjUzYPjAZt%2FgM6JEjGm5hiv6gwstinGOc0ZlgACX67q3jgDxMo%2FY%2B4rrbGUoaQw9UYJ0nTTKXNnPjhawsSzJdecTi%2FgAnuyJ95eYR44jjDMg1zjjGhGt%2B8xWE47bwladEpqAIO6ZR8NbDZX4mIkHpSMKUnXN8E92iPV4Gh87YfePg8lTIscqUM%2BDNIOAJOGlUaIVJr9gu2VwLrozvyegoG70i5vVIFRPC%2F4np%2BsyGOqN85ZvdYogEHqYMImRHmHuqbesvpl%2FTvjmfPqPIrvhLtYoxqE0wfbs3x5iFtovkcHOWAgZ5bU%2BV2zlzYvZvxPJgxMujJaDE3eR%2BbjmPk%2BygKFsO05uVKmzFb%2BL%2B5bqIS%2FfLHr%2F2gufFwOXbWCmdw5bm%2FP99fMSa9x6owg5qHuFMF7ASOGhuHDY%2FJO4rI5JfLb5PA8CBTl0DCopefYBjqkAbs%2FY%2BU271E0CLseewydRnswztFCYG0wpo5QKi7%2FLaGQC%2BXkBKl9KiV1dO0XudVyFbPxPaYpdYG7yRpZMu1h4pbro4bfd%2FTyoJjuClSedTDzbGQlZKhYCeU2%2FnjIAN9WPkWkG%2F%2BmV5hAxRP7Xup%2B%2FFn%2FtzNT4l%2FYptDkRDUYLRvVx%2BjYNvK6mTaXBOuWRMPO%2BPbmYBzhQHs%2Bz0uvUlswNuK0iZJd&X-Amz-Signature=6e27aaf4d22221266665bf606510da1164fca696726d8e27c1579a88fd40499b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652ZCHEB4%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T230521Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJIMEYCIQCklU97KBMvwVBo0RJuFknhqgioF%2BqhbcfQeLdTgIaQAwIhAI2KYjQ4k3jmA9lUeo7UXe6pnn%2F9u3x3Gnhk9lzOC8c2KogECP7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxbpDm72YvtppDwUbIq3AORNSGqEwMljiSDfqZT7dMOOjNtlzwneq6wzR4uI59rbtlx0hnPH3YvntfYWQuOO5S%2BWddzJZNha0KjVUfg7yrvCyb9PutCaVIabGFT3oOr9HdwsSvCXzJRusmqAgKoWE7%2Bd4GM5j%2B1gGnbeAiQMTcKhqAYav043ITiAr4ik9HGfgidE6rx6p88qSr%2BkP%2BVWQWVyhSUpgjUzYPjAZt%2FgM6JEjGm5hiv6gwstinGOc0ZlgACX67q3jgDxMo%2FY%2B4rrbGUoaQw9UYJ0nTTKXNnPjhawsSzJdecTi%2FgAnuyJ95eYR44jjDMg1zjjGhGt%2B8xWE47bwladEpqAIO6ZR8NbDZX4mIkHpSMKUnXN8E92iPV4Gh87YfePg8lTIscqUM%2BDNIOAJOGlUaIVJr9gu2VwLrozvyegoG70i5vVIFRPC%2F4np%2BsyGOqN85ZvdYogEHqYMImRHmHuqbesvpl%2FTvjmfPqPIrvhLtYoxqE0wfbs3x5iFtovkcHOWAgZ5bU%2BV2zlzYvZvxPJgxMujJaDE3eR%2BbjmPk%2BygKFsO05uVKmzFb%2BL%2B5bqIS%2FfLHr%2F2gufFwOXbWCmdw5bm%2FP99fMSa9x6owg5qHuFMF7ASOGhuHDY%2FJO4rI5JfLb5PA8CBTl0DCopefYBjqkAbs%2FY%2BU271E0CLseewydRnswztFCYG0wpo5QKi7%2FLaGQC%2BXkBKl9KiV1dO0XudVyFbPxPaYpdYG7yRpZMu1h4pbro4bfd%2FTyoJjuClSedTDzbGQlZKhYCeU2%2FnjIAN9WPkWkG%2F%2BmV5hAxRP7Xup%2B%2FFn%2FtzNT4l%2FYptDkRDUYLRvVx%2BjYNvK6mTaXBOuWRMPO%2BPbmYBzhQHs%2Bz0uvUlswNuK0iZJd&X-Amz-Signature=2438686da58009c89c8ff99e4289d659b27f005908c4f6d007525458a96666ec&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652ZCHEB4%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T230521Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJIMEYCIQCklU97KBMvwVBo0RJuFknhqgioF%2BqhbcfQeLdTgIaQAwIhAI2KYjQ4k3jmA9lUeo7UXe6pnn%2F9u3x3Gnhk9lzOC8c2KogECP7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxbpDm72YvtppDwUbIq3AORNSGqEwMljiSDfqZT7dMOOjNtlzwneq6wzR4uI59rbtlx0hnPH3YvntfYWQuOO5S%2BWddzJZNha0KjVUfg7yrvCyb9PutCaVIabGFT3oOr9HdwsSvCXzJRusmqAgKoWE7%2Bd4GM5j%2B1gGnbeAiQMTcKhqAYav043ITiAr4ik9HGfgidE6rx6p88qSr%2BkP%2BVWQWVyhSUpgjUzYPjAZt%2FgM6JEjGm5hiv6gwstinGOc0ZlgACX67q3jgDxMo%2FY%2B4rrbGUoaQw9UYJ0nTTKXNnPjhawsSzJdecTi%2FgAnuyJ95eYR44jjDMg1zjjGhGt%2B8xWE47bwladEpqAIO6ZR8NbDZX4mIkHpSMKUnXN8E92iPV4Gh87YfePg8lTIscqUM%2BDNIOAJOGlUaIVJr9gu2VwLrozvyegoG70i5vVIFRPC%2F4np%2BsyGOqN85ZvdYogEHqYMImRHmHuqbesvpl%2FTvjmfPqPIrvhLtYoxqE0wfbs3x5iFtovkcHOWAgZ5bU%2BV2zlzYvZvxPJgxMujJaDE3eR%2BbjmPk%2BygKFsO05uVKmzFb%2BL%2B5bqIS%2FfLHr%2F2gufFwOXbWCmdw5bm%2FP99fMSa9x6owg5qHuFMF7ASOGhuHDY%2FJO4rI5JfLb5PA8CBTl0DCopefYBjqkAbs%2FY%2BU271E0CLseewydRnswztFCYG0wpo5QKi7%2FLaGQC%2BXkBKl9KiV1dO0XudVyFbPxPaYpdYG7yRpZMu1h4pbro4bfd%2FTyoJjuClSedTDzbGQlZKhYCeU2%2FnjIAN9WPkWkG%2F%2BmV5hAxRP7Xup%2B%2FFn%2FtzNT4l%2FYptDkRDUYLRvVx%2BjYNvK6mTaXBOuWRMPO%2BPbmYBzhQHs%2Bz0uvUlswNuK0iZJd&X-Amz-Signature=430688c94d64b83f0090ab4d7bfc81abed3ab0bb3c468f67bc97ea8a66c154a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652ZCHEB4%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T230521Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJIMEYCIQCklU97KBMvwVBo0RJuFknhqgioF%2BqhbcfQeLdTgIaQAwIhAI2KYjQ4k3jmA9lUeo7UXe6pnn%2F9u3x3Gnhk9lzOC8c2KogECP7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxbpDm72YvtppDwUbIq3AORNSGqEwMljiSDfqZT7dMOOjNtlzwneq6wzR4uI59rbtlx0hnPH3YvntfYWQuOO5S%2BWddzJZNha0KjVUfg7yrvCyb9PutCaVIabGFT3oOr9HdwsSvCXzJRusmqAgKoWE7%2Bd4GM5j%2B1gGnbeAiQMTcKhqAYav043ITiAr4ik9HGfgidE6rx6p88qSr%2BkP%2BVWQWVyhSUpgjUzYPjAZt%2FgM6JEjGm5hiv6gwstinGOc0ZlgACX67q3jgDxMo%2FY%2B4rrbGUoaQw9UYJ0nTTKXNnPjhawsSzJdecTi%2FgAnuyJ95eYR44jjDMg1zjjGhGt%2B8xWE47bwladEpqAIO6ZR8NbDZX4mIkHpSMKUnXN8E92iPV4Gh87YfePg8lTIscqUM%2BDNIOAJOGlUaIVJr9gu2VwLrozvyegoG70i5vVIFRPC%2F4np%2BsyGOqN85ZvdYogEHqYMImRHmHuqbesvpl%2FTvjmfPqPIrvhLtYoxqE0wfbs3x5iFtovkcHOWAgZ5bU%2BV2zlzYvZvxPJgxMujJaDE3eR%2BbjmPk%2BygKFsO05uVKmzFb%2BL%2B5bqIS%2FfLHr%2F2gufFwOXbWCmdw5bm%2FP99fMSa9x6owg5qHuFMF7ASOGhuHDY%2FJO4rI5JfLb5PA8CBTl0DCopefYBjqkAbs%2FY%2BU271E0CLseewydRnswztFCYG0wpo5QKi7%2FLaGQC%2BXkBKl9KiV1dO0XudVyFbPxPaYpdYG7yRpZMu1h4pbro4bfd%2FTyoJjuClSedTDzbGQlZKhYCeU2%2FnjIAN9WPkWkG%2F%2BmV5hAxRP7Xup%2B%2FFn%2FtzNT4l%2FYptDkRDUYLRvVx%2BjYNvK6mTaXBOuWRMPO%2BPbmYBzhQHs%2Bz0uvUlswNuK0iZJd&X-Amz-Signature=989ff3c24c61f9c84dec273e99f1fb0c7a1b6224799dd344819060b9638fa555&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46642XY5JBH%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T230521Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDcaCXVzLXdlc3QtMiJHMEUCIErjA7h6BysVgWMG5y4YnSp%2FXCbGIh1i8706nZNtNfwDAiEA6izMdqjkA5zzYaPESz9ruSqtSHqMFU44l6HZnVndAMQqiAQI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBb7M22X4k5N%2Bci0uircA%2BmGOAyQkIWCKrn4UX0X98jrn2RbWIu%2BsnK6OC9s0wK%2BmltapuPrAU%2Famfc6zEQYCbjKP64WMSUmPCEWmUljfNhqjx4S7Lgi%2FppErx48%2FpmyXJmMRhAsjkPduuZDcuQI2s9XesaaS%2BjyM0OXDYpLU958TMQWMAmUo9jJnvjEV8ov1SCghmAgmEKcnZ2BO0hSPqqsUCpOIqBtb50BN%2B2AmoR1J5op1pXLV%2FBr5Q8Iwk%2BWh3RbKtw5u6uBNs6bi3S3ckuaer2y5QHHhJLmXCHHe0bHWsbS8Tsak2RZmJUuXRwnJoV1hmjcrtvboy8m9lboHM589eI94w%2FGJcCl9EbMtN%2FX1aSQUQgnJKmY%2FCObELzZmVmYvzv6%2FsCcMzsknOI6oumlv4CkU275q9Hcfe5fpSiiMsr7uXcALrh8pxrHCvoO35l%2Fs6uM%2FSPxG7oR5oAdiNVakScXllj8Uw3iUY4%2BFnf6JGCXqRSHZv06GRP21OGquGpv19jzqlhaAdvMT88bxyXJNLHclxbzwc29sN9t8NLdFHV9L1lOelQ4XE6NuynexIHoIy0e64DUGVo0byHWK1%2BO3AmFo7Z25%2BKOfSMGNCe2UISkxRMVhaSaI3fL68EUeThOcBnihsYbszbpMOKn59gGOqUBKszvfkFb%2Bn8r9BjJVCuF531gjnzW%2Brzu75tH05TNjK89PGgNJUGqZT51eqj1uVDM%2BfsqX3fvdHCTMyK8J8%2B4nQLSNgdMkYDPLjhenMMGR4oKYU4h%2B7%2B6oeaM%2FB57GfO6tWCb7ZDH%2FipjBoV6gVyIiHQzwdT2%2FatU66Jr9fCz2pWPTC1LbU4BZZxcHuhv7o%2BLwQZ40i51Tw%2FxwVjA0%2FgYgZ750Qkj&X-Amz-Signature=be5e2200d3d067225274250c5909dbdd6e4c6bd32e0477ecaa8078cf989f864a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RPY6TPGL%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T230522Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJHMEUCIFgFM033%2Ba4BXXbm3FgQ1kvWw3y%2FfC%2FOZYZqlC0S4CBbAiEApmjcUaXNY%2FICkQ5gdH053aT4Xyaa4VCnwXwcX7oUC9sqiAQI%2Fv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCpk1fiX2sAj1SFIDircAxJeOLK2fJdC%2BVAFjMb%2B7TupEGv5cqDsvRniMcuM3nDnc86DfZ5qigLEhWK%2FBq2%2Bjo8%2Bd%2FZ12xemQR7LBlktS54gHQXNnkh%2B8ittzcg8bvN6vjs8XSWnqAn9i6JjCzN1pwOdXAfO1Enl3L3NrMQaJq2VWOQFHpMQy0WG%2FlLSKJqPnR4V3y2Y0mz1nisMC4tQujE797Azw3jhstnA2zVVQS4Wh6WPeEDQwOH%2FmkiJo5d6l8wohp5xKdDqbxbPLQZ2z7q2MnmwC%2F%2Fys5zWghrycSfUWtvhQkvWE3fqUrPP9ee3KcAk0%2B1S9f17fG76CnaxXsDBhput13NNZ9EMrppWW7V1SYM%2F7UOTv2vSD%2BkDPgFRmhF9d%2F%2FR8si%2FcrdeAzoQt2bWywDIB1QZ2VPXdHAPY4cfzG5A3jdnaVxyxbVdWqkAVKqVNnARSdTJL9s8sUT%2BE5lJM742Ggw8Nubz%2FTzWmQuoOKjpqsqL6GpGgRTKvGxrcII5Snk9TECQ5XbeQp0TSs2ufP6ccFZJRen3PTEF3vl5C%2F0hjGJCKRZH2Qv7nsEJXb2ZNPOanGK%2FQDLVcD1VhNvIk4GdqwGE7O%2F3Ah53sywPfvimZtTOKgo7dzIoctczbUT7HmGyTqdX2zEqMJil59gGOqUBRkB8eRqAblAMO%2B9Z2HK7NJynqsIclW0zknGrmI4urrAwYBro%2BWDGs5uhXI9RfXkbZjEej2ZUZW2pf%2F8EPofiTZ48vmhZckX0TV%2BhjbHUhKEKCCGa5of1OHC7OS9v0CipgMMaNGzz2Z5oHQAOa8pzsbOsYuILEoaxxemziKhnHl%2FitMt6W7nN8YuFzRBEtsPu0QjE7GBJZtWfxKbzt5dyQTk7o1vb&X-Amz-Signature=90a022b565dac9ca799ffd5cd507a0e36c76fc2b1ceef78420e8f6be3f34d795&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RPY6TPGL%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T230522Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJHMEUCIFgFM033%2Ba4BXXbm3FgQ1kvWw3y%2FfC%2FOZYZqlC0S4CBbAiEApmjcUaXNY%2FICkQ5gdH053aT4Xyaa4VCnwXwcX7oUC9sqiAQI%2Fv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCpk1fiX2sAj1SFIDircAxJeOLK2fJdC%2BVAFjMb%2B7TupEGv5cqDsvRniMcuM3nDnc86DfZ5qigLEhWK%2FBq2%2Bjo8%2Bd%2FZ12xemQR7LBlktS54gHQXNnkh%2B8ittzcg8bvN6vjs8XSWnqAn9i6JjCzN1pwOdXAfO1Enl3L3NrMQaJq2VWOQFHpMQy0WG%2FlLSKJqPnR4V3y2Y0mz1nisMC4tQujE797Azw3jhstnA2zVVQS4Wh6WPeEDQwOH%2FmkiJo5d6l8wohp5xKdDqbxbPLQZ2z7q2MnmwC%2F%2Fys5zWghrycSfUWtvhQkvWE3fqUrPP9ee3KcAk0%2B1S9f17fG76CnaxXsDBhput13NNZ9EMrppWW7V1SYM%2F7UOTv2vSD%2BkDPgFRmhF9d%2F%2FR8si%2FcrdeAzoQt2bWywDIB1QZ2VPXdHAPY4cfzG5A3jdnaVxyxbVdWqkAVKqVNnARSdTJL9s8sUT%2BE5lJM742Ggw8Nubz%2FTzWmQuoOKjpqsqL6GpGgRTKvGxrcII5Snk9TECQ5XbeQp0TSs2ufP6ccFZJRen3PTEF3vl5C%2F0hjGJCKRZH2Qv7nsEJXb2ZNPOanGK%2FQDLVcD1VhNvIk4GdqwGE7O%2F3Ah53sywPfvimZtTOKgo7dzIoctczbUT7HmGyTqdX2zEqMJil59gGOqUBRkB8eRqAblAMO%2B9Z2HK7NJynqsIclW0zknGrmI4urrAwYBro%2BWDGs5uhXI9RfXkbZjEej2ZUZW2pf%2F8EPofiTZ48vmhZckX0TV%2BhjbHUhKEKCCGa5of1OHC7OS9v0CipgMMaNGzz2Z5oHQAOa8pzsbOsYuILEoaxxemziKhnHl%2FitMt6W7nN8YuFzRBEtsPu0QjE7GBJZtWfxKbzt5dyQTk7o1vb&X-Amz-Signature=c72751c21e2a993d8b2d04d356452d355849334da2e2d5c78b6dd0982149868e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
