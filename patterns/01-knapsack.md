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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666JHMTFBQ%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T232931Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD3Y9dQq8hbMF9IG7FV5uQgU8zgrvNcOMQlb7RLwYrKWAIgZaH3B5KZeoHALOZUuGQdkvlbESz7hbLkHdRC5Uu2Wf8q%2FwMIWxAAGgw2Mzc0MjMxODM4MDUiDP6yf3EG7GROLAqnwyrcA9njRQyPeIbiTQLpkqiBhUQd2Q9wXPFmnoLQO3kVN1Dnmk%2FMiMU2X1mQShbrOTJziFn%2FTaVF%2Fm6AQN7HggJhXDVjmqC31P8bVlxsghwhQlj2OaRtx6vCZoamSQrEdlV7vyQ4vh3XIKWZ1PekfCrcMnfbX98Kztnv1YzeDrNGztYitWfHnl9kJwEDeXzx2J2XlRJ17vip5D4IYkDZBDXnKc3eQ82eMLOGovRc5pXX6IMZz45rs2wyvLyUSmOT0QEnW985Im7YRGwS3%2BJaG80AuI1K0lRSSpXZs5%2BksnQwKV29ypGbtbewbRuG1Oj71z1hmsqxPZD7F43VULfkY49jHqskDmzUASAxXHx%2BWK7s0NubKHCkhdIF%2FrSqbOHcxRpfPtlDefE7L3jxKsbOcN2HWv1cwyxjpkZn8VZ%2BJ9nIsaAnN3fPW8OYdpnf9ToPbGn3%2FpOH4LuwBiikCpJp0OdP%2Bm8E%2FUiBlW9p%2BSYn2jRB%2BdcqnV3h7rPxrTN8Lc961V9DBPzn%2FxRBqcGkJEeHN0QT6XSny%2FUGnSg5aikYTsIm6htkCe4zAnsJLXKQslWFypEj8VrrQc7nv1hIkLRA3lU9sBnVFtJwQ9%2BZKb%2Bz1ozLtIqP6hidP30IUuors2JoMP66%2B9gGOqUBL08uYF9%2Fm0A%2B2%2FZI8zi92lftqzGIAbQA5TqXUezArsTYBj%2BhE0ES4IkKMsjQq6fhDV%2FtxPXS7sJyoMuUKmW0hhSMOkDooF6zDx71ztrspg6KeCC2nk%2BON1tSNsc3P5ZCZDGEBwnstgcnpIMEYgF2xBCgruHqihK8FtoxXrnVEHJFdF%2BSJRmF4hhXd4sJFyHLfjLzMfbWmo9e4lQ6DUmRcbkJp5F5&X-Amz-Signature=ac81fd0013eec654e833f765c87b4501237fdcc45f160633cd1e55db5d4dcecf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d2794061c3b9a0fb&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666JHMTFBQ%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T232931Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD3Y9dQq8hbMF9IG7FV5uQgU8zgrvNcOMQlb7RLwYrKWAIgZaH3B5KZeoHALOZUuGQdkvlbESz7hbLkHdRC5Uu2Wf8q%2FwMIWxAAGgw2Mzc0MjMxODM4MDUiDP6yf3EG7GROLAqnwyrcA9njRQyPeIbiTQLpkqiBhUQd2Q9wXPFmnoLQO3kVN1Dnmk%2FMiMU2X1mQShbrOTJziFn%2FTaVF%2Fm6AQN7HggJhXDVjmqC31P8bVlxsghwhQlj2OaRtx6vCZoamSQrEdlV7vyQ4vh3XIKWZ1PekfCrcMnfbX98Kztnv1YzeDrNGztYitWfHnl9kJwEDeXzx2J2XlRJ17vip5D4IYkDZBDXnKc3eQ82eMLOGovRc5pXX6IMZz45rs2wyvLyUSmOT0QEnW985Im7YRGwS3%2BJaG80AuI1K0lRSSpXZs5%2BksnQwKV29ypGbtbewbRuG1Oj71z1hmsqxPZD7F43VULfkY49jHqskDmzUASAxXHx%2BWK7s0NubKHCkhdIF%2FrSqbOHcxRpfPtlDefE7L3jxKsbOcN2HWv1cwyxjpkZn8VZ%2BJ9nIsaAnN3fPW8OYdpnf9ToPbGn3%2FpOH4LuwBiikCpJp0OdP%2Bm8E%2FUiBlW9p%2BSYn2jRB%2BdcqnV3h7rPxrTN8Lc961V9DBPzn%2FxRBqcGkJEeHN0QT6XSny%2FUGnSg5aikYTsIm6htkCe4zAnsJLXKQslWFypEj8VrrQc7nv1hIkLRA3lU9sBnVFtJwQ9%2BZKb%2Bz1ozLtIqP6hidP30IUuors2JoMP66%2B9gGOqUBL08uYF9%2Fm0A%2B2%2FZI8zi92lftqzGIAbQA5TqXUezArsTYBj%2BhE0ES4IkKMsjQq6fhDV%2FtxPXS7sJyoMuUKmW0hhSMOkDooF6zDx71ztrspg6KeCC2nk%2BON1tSNsc3P5ZCZDGEBwnstgcnpIMEYgF2xBCgruHqihK8FtoxXrnVEHJFdF%2BSJRmF4hhXd4sJFyHLfjLzMfbWmo9e4lQ6DUmRcbkJp5F5&X-Amz-Signature=624a40141e62c51b3c7f38e973e3d16e345fdb91cacd7541813a9af5ef6acd1b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=dc14753251dd6aa3&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666JHMTFBQ%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T232931Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD3Y9dQq8hbMF9IG7FV5uQgU8zgrvNcOMQlb7RLwYrKWAIgZaH3B5KZeoHALOZUuGQdkvlbESz7hbLkHdRC5Uu2Wf8q%2FwMIWxAAGgw2Mzc0MjMxODM4MDUiDP6yf3EG7GROLAqnwyrcA9njRQyPeIbiTQLpkqiBhUQd2Q9wXPFmnoLQO3kVN1Dnmk%2FMiMU2X1mQShbrOTJziFn%2FTaVF%2Fm6AQN7HggJhXDVjmqC31P8bVlxsghwhQlj2OaRtx6vCZoamSQrEdlV7vyQ4vh3XIKWZ1PekfCrcMnfbX98Kztnv1YzeDrNGztYitWfHnl9kJwEDeXzx2J2XlRJ17vip5D4IYkDZBDXnKc3eQ82eMLOGovRc5pXX6IMZz45rs2wyvLyUSmOT0QEnW985Im7YRGwS3%2BJaG80AuI1K0lRSSpXZs5%2BksnQwKV29ypGbtbewbRuG1Oj71z1hmsqxPZD7F43VULfkY49jHqskDmzUASAxXHx%2BWK7s0NubKHCkhdIF%2FrSqbOHcxRpfPtlDefE7L3jxKsbOcN2HWv1cwyxjpkZn8VZ%2BJ9nIsaAnN3fPW8OYdpnf9ToPbGn3%2FpOH4LuwBiikCpJp0OdP%2Bm8E%2FUiBlW9p%2BSYn2jRB%2BdcqnV3h7rPxrTN8Lc961V9DBPzn%2FxRBqcGkJEeHN0QT6XSny%2FUGnSg5aikYTsIm6htkCe4zAnsJLXKQslWFypEj8VrrQc7nv1hIkLRA3lU9sBnVFtJwQ9%2BZKb%2Bz1ozLtIqP6hidP30IUuors2JoMP66%2B9gGOqUBL08uYF9%2Fm0A%2B2%2FZI8zi92lftqzGIAbQA5TqXUezArsTYBj%2BhE0ES4IkKMsjQq6fhDV%2FtxPXS7sJyoMuUKmW0hhSMOkDooF6zDx71ztrspg6KeCC2nk%2BON1tSNsc3P5ZCZDGEBwnstgcnpIMEYgF2xBCgruHqihK8FtoxXrnVEHJFdF%2BSJRmF4hhXd4sJFyHLfjLzMfbWmo9e4lQ6DUmRcbkJp5F5&X-Amz-Signature=d48090711f4ff5ab0b070baa8e3f0f39baa2f277c2890d2f47f1c752f24cda08&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7e3989e102a086c2&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666IFMUSSG%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T232932Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAfNmkUAuLaouUKh30rdXgdk174w4NGn0%2BPT1t%2FX%2Fx2PAiEA3mSawP3%2B6L73JKCYP3bBzzHreAzv1iiH0QFXjeWWmkcq%2FwMIYBAAGgw2Mzc0MjMxODM4MDUiDLWSRjgAJttxUgzUmircA0qa7XLPMjb6Yi3VIiQt468Anc1X%2Bsr3WMEF01F0va8JzBafyxuUhctancb%2BpA1LTW2tZkacAyui35LNnDI%2BGDDrVhP6ZO3o4ClWjmJGkf2WoN6CtR6lwLkP9RKb1b%2BP8iKwTLURlVQaiISodDV3mbLoLMlS%2BGYQ4aBhrFjufj8%2FXU3Yyemzb6Nw6No360Ds0s5B%2BY%2FeAGYhSQ3%2Bw%2F%2FFq%2BxTzb6zJCorp9uymtW%2BjGVtyVP2rc2ZK%2FekZNzpIRrU9XXf%2FkckL%2BNPXdKQDjtpKpv6RO4U9iHTrNJVlA%2FT0mGWHKipCQYaoXgZ0IDMBiYvDQGVDW%2F9esdWJMguVJAnfxpLmI7U6R2jjC%2BhLN%2B5uHt5iuKsppY92R4sUfHL4kpHuO9plk%2F26%2F4pfZ7Frb7xKniGauHIuaCOHf8i7oI9tXr6xRUWgByfGOBKJPycAyIxKJ%2FSRi42Fa4pvdBxwB7B3v6GkxYJ%2F81OaO2wjVM2h7lfkZxjyC266XxATJ4Sv%2FI7vkv1DBH6Oj5%2BcAO8W0v4jYdp%2Fw4EiCoq2VTEXkAZMgrUnGiOOtiljyiP6PB%2FL%2B6RApu24KNGjii0yuEE8lKlZA0wlL61LvnQW%2FukHviido6yX%2B2aVfY7H1m5tccWMKfS%2FNgGOqUBgIhBOrXLnV6PxE%2BaGg9x6sXzUCmVtK57bXZ%2ByDnq%2Bb8nLeE0D6v273dx3Oaf7HTWU2EOdI%2FaoQOneJGpbDx%2FlNQUesn%2FYgnn6NJHLKpMYjBHnwq33AObs88b1Ar5L9JVykAGZh4JL2DjBFlVwC2eYS1p%2Bo5awWwiJfBptS4iWkwfF5DupqpcxpB6Xu5a7ZkFA9URhbHwIUmlQmJqo%2F6o0F1sqgZN&X-Amz-Signature=b204250367acb7052f9791725f51def20554697f86ceeed4ae12ca2b65813fff&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a2f8fe8d7ad6b1d6&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666IFMUSSG%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T232932Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAfNmkUAuLaouUKh30rdXgdk174w4NGn0%2BPT1t%2FX%2Fx2PAiEA3mSawP3%2B6L73JKCYP3bBzzHreAzv1iiH0QFXjeWWmkcq%2FwMIYBAAGgw2Mzc0MjMxODM4MDUiDLWSRjgAJttxUgzUmircA0qa7XLPMjb6Yi3VIiQt468Anc1X%2Bsr3WMEF01F0va8JzBafyxuUhctancb%2BpA1LTW2tZkacAyui35LNnDI%2BGDDrVhP6ZO3o4ClWjmJGkf2WoN6CtR6lwLkP9RKb1b%2BP8iKwTLURlVQaiISodDV3mbLoLMlS%2BGYQ4aBhrFjufj8%2FXU3Yyemzb6Nw6No360Ds0s5B%2BY%2FeAGYhSQ3%2Bw%2F%2FFq%2BxTzb6zJCorp9uymtW%2BjGVtyVP2rc2ZK%2FekZNzpIRrU9XXf%2FkckL%2BNPXdKQDjtpKpv6RO4U9iHTrNJVlA%2FT0mGWHKipCQYaoXgZ0IDMBiYvDQGVDW%2F9esdWJMguVJAnfxpLmI7U6R2jjC%2BhLN%2B5uHt5iuKsppY92R4sUfHL4kpHuO9plk%2F26%2F4pfZ7Frb7xKniGauHIuaCOHf8i7oI9tXr6xRUWgByfGOBKJPycAyIxKJ%2FSRi42Fa4pvdBxwB7B3v6GkxYJ%2F81OaO2wjVM2h7lfkZxjyC266XxATJ4Sv%2FI7vkv1DBH6Oj5%2BcAO8W0v4jYdp%2Fw4EiCoq2VTEXkAZMgrUnGiOOtiljyiP6PB%2FL%2B6RApu24KNGjii0yuEE8lKlZA0wlL61LvnQW%2FukHviido6yX%2B2aVfY7H1m5tccWMKfS%2FNgGOqUBgIhBOrXLnV6PxE%2BaGg9x6sXzUCmVtK57bXZ%2ByDnq%2Bb8nLeE0D6v273dx3Oaf7HTWU2EOdI%2FaoQOneJGpbDx%2FlNQUesn%2FYgnn6NJHLKpMYjBHnwq33AObs88b1Ar5L9JVykAGZh4JL2DjBFlVwC2eYS1p%2Bo5awWwiJfBptS4iWkwfF5DupqpcxpB6Xu5a7ZkFA9URhbHwIUmlQmJqo%2F6o0F1sqgZN&X-Amz-Signature=7fa875001d2748cd5b1bd3b039fbc143079eeede15662637e1849c95d5214199&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=56e99f491a007630&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666IFMUSSG%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T232932Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAfNmkUAuLaouUKh30rdXgdk174w4NGn0%2BPT1t%2FX%2Fx2PAiEA3mSawP3%2B6L73JKCYP3bBzzHreAzv1iiH0QFXjeWWmkcq%2FwMIYBAAGgw2Mzc0MjMxODM4MDUiDLWSRjgAJttxUgzUmircA0qa7XLPMjb6Yi3VIiQt468Anc1X%2Bsr3WMEF01F0va8JzBafyxuUhctancb%2BpA1LTW2tZkacAyui35LNnDI%2BGDDrVhP6ZO3o4ClWjmJGkf2WoN6CtR6lwLkP9RKb1b%2BP8iKwTLURlVQaiISodDV3mbLoLMlS%2BGYQ4aBhrFjufj8%2FXU3Yyemzb6Nw6No360Ds0s5B%2BY%2FeAGYhSQ3%2Bw%2F%2FFq%2BxTzb6zJCorp9uymtW%2BjGVtyVP2rc2ZK%2FekZNzpIRrU9XXf%2FkckL%2BNPXdKQDjtpKpv6RO4U9iHTrNJVlA%2FT0mGWHKipCQYaoXgZ0IDMBiYvDQGVDW%2F9esdWJMguVJAnfxpLmI7U6R2jjC%2BhLN%2B5uHt5iuKsppY92R4sUfHL4kpHuO9plk%2F26%2F4pfZ7Frb7xKniGauHIuaCOHf8i7oI9tXr6xRUWgByfGOBKJPycAyIxKJ%2FSRi42Fa4pvdBxwB7B3v6GkxYJ%2F81OaO2wjVM2h7lfkZxjyC266XxATJ4Sv%2FI7vkv1DBH6Oj5%2BcAO8W0v4jYdp%2Fw4EiCoq2VTEXkAZMgrUnGiOOtiljyiP6PB%2FL%2B6RApu24KNGjii0yuEE8lKlZA0wlL61LvnQW%2FukHviido6yX%2B2aVfY7H1m5tccWMKfS%2FNgGOqUBgIhBOrXLnV6PxE%2BaGg9x6sXzUCmVtK57bXZ%2ByDnq%2Bb8nLeE0D6v273dx3Oaf7HTWU2EOdI%2FaoQOneJGpbDx%2FlNQUesn%2FYgnn6NJHLKpMYjBHnwq33AObs88b1Ar5L9JVykAGZh4JL2DjBFlVwC2eYS1p%2Bo5awWwiJfBptS4iWkwfF5DupqpcxpB6Xu5a7ZkFA9URhbHwIUmlQmJqo%2F6o0F1sqgZN&X-Amz-Signature=dae819ab1d9ddd3a8ab8897d6090eb33babea2693fbc1ac7251bf1f3867006b3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=33a099d25d75f7e6&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666IFMUSSG%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T232932Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAfNmkUAuLaouUKh30rdXgdk174w4NGn0%2BPT1t%2FX%2Fx2PAiEA3mSawP3%2B6L73JKCYP3bBzzHreAzv1iiH0QFXjeWWmkcq%2FwMIYBAAGgw2Mzc0MjMxODM4MDUiDLWSRjgAJttxUgzUmircA0qa7XLPMjb6Yi3VIiQt468Anc1X%2Bsr3WMEF01F0va8JzBafyxuUhctancb%2BpA1LTW2tZkacAyui35LNnDI%2BGDDrVhP6ZO3o4ClWjmJGkf2WoN6CtR6lwLkP9RKb1b%2BP8iKwTLURlVQaiISodDV3mbLoLMlS%2BGYQ4aBhrFjufj8%2FXU3Yyemzb6Nw6No360Ds0s5B%2BY%2FeAGYhSQ3%2Bw%2F%2FFq%2BxTzb6zJCorp9uymtW%2BjGVtyVP2rc2ZK%2FekZNzpIRrU9XXf%2FkckL%2BNPXdKQDjtpKpv6RO4U9iHTrNJVlA%2FT0mGWHKipCQYaoXgZ0IDMBiYvDQGVDW%2F9esdWJMguVJAnfxpLmI7U6R2jjC%2BhLN%2B5uHt5iuKsppY92R4sUfHL4kpHuO9plk%2F26%2F4pfZ7Frb7xKniGauHIuaCOHf8i7oI9tXr6xRUWgByfGOBKJPycAyIxKJ%2FSRi42Fa4pvdBxwB7B3v6GkxYJ%2F81OaO2wjVM2h7lfkZxjyC266XxATJ4Sv%2FI7vkv1DBH6Oj5%2BcAO8W0v4jYdp%2Fw4EiCoq2VTEXkAZMgrUnGiOOtiljyiP6PB%2FL%2B6RApu24KNGjii0yuEE8lKlZA0wlL61LvnQW%2FukHviido6yX%2B2aVfY7H1m5tccWMKfS%2FNgGOqUBgIhBOrXLnV6PxE%2BaGg9x6sXzUCmVtK57bXZ%2ByDnq%2Bb8nLeE0D6v273dx3Oaf7HTWU2EOdI%2FaoQOneJGpbDx%2FlNQUesn%2FYgnn6NJHLKpMYjBHnwq33AObs88b1Ar5L9JVykAGZh4JL2DjBFlVwC2eYS1p%2Bo5awWwiJfBptS4iWkwfF5DupqpcxpB6Xu5a7ZkFA9URhbHwIUmlQmJqo%2F6o0F1sqgZN&X-Amz-Signature=792d4f8f67df12abbc4865896d2df7c76be28dcce073381494eefdb05075868e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5aa22a7517f558cf&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667D6KFOFQ%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T232932Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCwmHcfOkw0%2Fbfhkcr9UHYMfatbH2hj2Ge0eJRd%2BQ%2FV0QIhAKuw6nCgCqWI1AsBWy8AFhoYYIFd60Qcc8vX5PJ1VRVUKv8DCGAQABoMNjM3NDIzMTgzODA1IgwNJweaAHZLy%2FqUAfEq3ANx0%2FdTeM%2BVIg8T2iC9Wga%2Fp7cV%2F677kYO2Mu0xzNMlQAIOb5p%2FRn%2FAg7wmZ3EGK09So0sxzZwKBAkMe6uic9IKuXse6ZmsjKL%2F4eDxNXXqyEGYMhNGMJ4l%2B78GI3GzEAmb%2BAk3ALYO0U%2BB0p03QSdqokNzS1iyZKSFuvsrKSBkpP5xr8iY1KPpby9ypfs3NI%2BsTYIjRAFwXoiDoq5sRrNAnq9rxS%2FLzovxjDY1OlzrBwuEOoDcEI2DjO31ruHTBUzXnFawIiri4Uo8vPkinZMnBjf15mvvnlRI9hlecaQ%2FopkoK98SkfqOcoCb8SMIclNo%2FZj0SE%2FoqRsmgQcIioeqg9a16D6hOFs60K%2FZD3FkDpb1I0DtHR%2Bcg49UmCSadSAz4ieGYV2sK0YmttPgGnVrYMnfXMYTDVDPov19QJWrY0fysLOkXuHThnZ3N1s%2B%2B%2B7X5iWyXbdIAzjtKDxKetPTGHIIPygPQjde7Ju22XbRQZ0wM8RA6RaRartlczVX%2Bhcg%2FmH37K9Roha3Y5pHnmGCQm%2FBPe3edCEJJFRX99TMUTdIq2FpRyTcCfDWUTa0fPNYKxPPPp%2FSwxZ8h8CinqL02cFFhoZNSHqhlFPYprg5LLJOkOzz2O5WBXXP%2BTCZ0vzYBjqkAafQ0gi85XGTk%2B%2FMtmftOuM8ngWOJyBSqZAiBrxDJn3JAEDmzk1VDAD15NsZY%2BJPXf0rzG79d1yU5yl9%2FDHWkXjVPlGN%2BQKxMQ%2FKELoRZtzXV8NW1wo1XwFGstEEOe3nTYPC4Evl2gR%2Fdr8mse63CZNHyOOU3RILzTaEWC0YzINxvlOB8Q7nwJE6Z24INcZkgdAFP3vAiDEus8jPR83V7Ntf7jVr&X-Amz-Signature=57630df9991a31cf76a8cabc08bea077866f9a32c6d1eca557c17a1ffc7692b6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b0c75369fba8b60d&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TQ4PBNFP%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T232933Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDLuM3d%2BxeY90TEn6iXf27xQ5qkrjLEDAVFRcAEpi9LVAiEAw8cIlS%2BI8veAekOHFsVx%2BYHwr%2Bs%2FLJrnDtVii4NtTKkq%2FwMIYBAAGgw2Mzc0MjMxODM4MDUiDHVTbkKR%2FMIQI8zugircAyLvfVwa3L7Lmouo7RAOzSGKjQjZaCHxS3lgy%2BNFYmQ2%2FB1B5IFH4kYVR%2Fy%2Fc%2Fi0q4Qvgt6y81Q3aLNnclrPtqGwbbBuDcvmsvHyAmVyuzFA5F8WTMzJfe4Ge%2BnmccN%2Frdk3gAYda2K7faTRM02v3Ka1iYk%2BMdONB07pbbaoHItLuPQYvePe05SUOAE4jZpxi6dmwFDI0luwTTjAZRwFJnP3uBsFllDYf8U9jJx6TyV2rTg3%2Fg88peGdFkpzU1D3aNj%2BcYV9iz%2FoytClBHN6gFRrEMFG%2Bkifi6zEUFBoocS2nE4Drgc9fdyYUfekmp9bl2WaxVTKxMvPQK1jONNxjwPcMJMHwqpYTSYcl8b87njDEI4XRPpXBmQqmlmUtfSuAx%2B0sDMA1pWEwjz73EFggpxNlcClQQ7fiU6GZsoc1Bz%2FN%2BaOS%2B078zTsSvRrqWlFoOeCsY61ZIt1Cx7SbVasrxK4wQ%2F0EqYInd6u4yl9tZtiSZUgVvNooF11FpYXVv0zrwghos549gdR19%2FVuOKEIEJQgPrYBFbgrjiRHhojcVXdYKJAK6sZxXWxVRbxSVuAqhrn8S50FvVfSLbd%2BP9jNfjiDzKq4jIaygVgMqf7fe4GSdwDa7ZoxWVnlk46MNbS%2FNgGOqUBnTuhi9o4C6TShJPhutrQ5EIOVGGa%2BeVd9oiR0PBYr%2BzaQhO%2FuInGQxoYy2IPnRzRUF8wA0ykBlNwzHg0xMbbIleDVsKC5WjKWM3H%2BjaQ5VEo4OEhUPJRaK4RtzEfsXHTVB%2BmGzAP94A6M%2FdnPK1aivXkFn8FycsHjgNX9zk%2Fso9Yj1Nx9K5MIREpk%2BdpBx3Gr%2FnxdFUjKwZVcsaL9KecKibPj%2Bgu&X-Amz-Signature=8b84c874b5686ce261409b1a29f6fac850a94531df48186a32788338150b6115&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6e1817d68b72d011&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TQ4PBNFP%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T232933Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDLuM3d%2BxeY90TEn6iXf27xQ5qkrjLEDAVFRcAEpi9LVAiEAw8cIlS%2BI8veAekOHFsVx%2BYHwr%2Bs%2FLJrnDtVii4NtTKkq%2FwMIYBAAGgw2Mzc0MjMxODM4MDUiDHVTbkKR%2FMIQI8zugircAyLvfVwa3L7Lmouo7RAOzSGKjQjZaCHxS3lgy%2BNFYmQ2%2FB1B5IFH4kYVR%2Fy%2Fc%2Fi0q4Qvgt6y81Q3aLNnclrPtqGwbbBuDcvmsvHyAmVyuzFA5F8WTMzJfe4Ge%2BnmccN%2Frdk3gAYda2K7faTRM02v3Ka1iYk%2BMdONB07pbbaoHItLuPQYvePe05SUOAE4jZpxi6dmwFDI0luwTTjAZRwFJnP3uBsFllDYf8U9jJx6TyV2rTg3%2Fg88peGdFkpzU1D3aNj%2BcYV9iz%2FoytClBHN6gFRrEMFG%2Bkifi6zEUFBoocS2nE4Drgc9fdyYUfekmp9bl2WaxVTKxMvPQK1jONNxjwPcMJMHwqpYTSYcl8b87njDEI4XRPpXBmQqmlmUtfSuAx%2B0sDMA1pWEwjz73EFggpxNlcClQQ7fiU6GZsoc1Bz%2FN%2BaOS%2B078zTsSvRrqWlFoOeCsY61ZIt1Cx7SbVasrxK4wQ%2F0EqYInd6u4yl9tZtiSZUgVvNooF11FpYXVv0zrwghos549gdR19%2FVuOKEIEJQgPrYBFbgrjiRHhojcVXdYKJAK6sZxXWxVRbxSVuAqhrn8S50FvVfSLbd%2BP9jNfjiDzKq4jIaygVgMqf7fe4GSdwDa7ZoxWVnlk46MNbS%2FNgGOqUBnTuhi9o4C6TShJPhutrQ5EIOVGGa%2BeVd9oiR0PBYr%2BzaQhO%2FuInGQxoYy2IPnRzRUF8wA0ykBlNwzHg0xMbbIleDVsKC5WjKWM3H%2BjaQ5VEo4OEhUPJRaK4RtzEfsXHTVB%2BmGzAP94A6M%2FdnPK1aivXkFn8FycsHjgNX9zk%2Fso9Yj1Nx9K5MIREpk%2BdpBx3Gr%2FnxdFUjKwZVcsaL9KecKibPj%2Bgu&X-Amz-Signature=517ca77a9ff7b0416106faccaa4028d9e30903fb33268c98bdd4f12dcb133290&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c2a008d46bcb1954&x-notion-source=api)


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
