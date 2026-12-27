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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TYOH54PO%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T150441Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCtdIHPq4YjOO4jRLnQmsWT%2BquB4ueb0QlfZpY%2BnDo83wIgbWI40AMQTg5jsjrLWkVSpt1CyrDUW7Clil635uMPxk4qlwQIpv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFpXE4cRqdOOOG9W8SrrAynN44k3aSXPcYg9yFYmFHenWjMgN0EOx0Gpnk3UbZnT5OFzA7XhwhuIJHP5px%2FlQlZLhxCFWbyjvaZTJeuQj8oQSQEqyBmOHKOpwYhuqGBYjcQCZrzLm5gR6O8hyC9CgrZLuyulnfVDCC65Bd0ZW3KmUlzhSlv3qYFaFeXBblBWTTWcFoL1MUz3RIz7K0BWbbgWyh9Bs4yaotNPSlIIpWeAV9wkOgY8yhPo2o5XhJfJuKO8OrL11AuGsU6iMX70lIZb6Jigfnkb3h1rPtIQDAne9vMTwDuCTNT1KRJv5KNwPMLqT364klnVMkUDP%2BZGumA%2BbRqZtErs%2FoKGKCQ0f6Z5Y6pMS3QA3czvrSRzHzSgXm%2FPsTaM4A1zkSODal5YzRg3cgSuGlXeoOynjpFnONQ2bR3bMXVHzCTjtk6szZq2DGD%2FVHALX6G3o1hbqEmDoFZpOG%2FSxEYaN6TGPnZ9JzR783u7y342qiKOu4kWOyTQf0fkcddNTlCnIy0OHOzqpqTwQdkydbTNkBL1%2BexPCm7nbR3CB7vuE0eso5QWRJv4npsKbAztullnyWllTJG3r%2B5xLqKwYVUZOUu9wHnpXcAcnMJa78RgoPv2GD%2FGys%2FDKH0wpphlOCxmoXqXog%2FtpGqmXEpDfMFHJ6RFMO%2B4xNkGOpYBiE8MWMlzAWsH6EuI3Ma2rpJAy%2Fy71z1ZCmfFd44kEMahc8dCRrUGHJi8RKIx66pi0bMUIRPMGIcamQZ40MKWCBItVl3oEBY%2BAvSGfA%2FY43mgZIuz%2F8lgcJDJKtssCjy1ZeoN%2FutFc0y0EdcMhNBoknSOMlR89DmLVh50vVS%2F9wnUec4IJfSJ%2BaHy991GDlE62j2m6AAw&X-Amz-Signature=686b1733789f95e7eb2b9be606ecf0776335c844a7a143f9f741c084d4942a40&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e8c3d0f655799103&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TYOH54PO%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T150441Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCtdIHPq4YjOO4jRLnQmsWT%2BquB4ueb0QlfZpY%2BnDo83wIgbWI40AMQTg5jsjrLWkVSpt1CyrDUW7Clil635uMPxk4qlwQIpv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFpXE4cRqdOOOG9W8SrrAynN44k3aSXPcYg9yFYmFHenWjMgN0EOx0Gpnk3UbZnT5OFzA7XhwhuIJHP5px%2FlQlZLhxCFWbyjvaZTJeuQj8oQSQEqyBmOHKOpwYhuqGBYjcQCZrzLm5gR6O8hyC9CgrZLuyulnfVDCC65Bd0ZW3KmUlzhSlv3qYFaFeXBblBWTTWcFoL1MUz3RIz7K0BWbbgWyh9Bs4yaotNPSlIIpWeAV9wkOgY8yhPo2o5XhJfJuKO8OrL11AuGsU6iMX70lIZb6Jigfnkb3h1rPtIQDAne9vMTwDuCTNT1KRJv5KNwPMLqT364klnVMkUDP%2BZGumA%2BbRqZtErs%2FoKGKCQ0f6Z5Y6pMS3QA3czvrSRzHzSgXm%2FPsTaM4A1zkSODal5YzRg3cgSuGlXeoOynjpFnONQ2bR3bMXVHzCTjtk6szZq2DGD%2FVHALX6G3o1hbqEmDoFZpOG%2FSxEYaN6TGPnZ9JzR783u7y342qiKOu4kWOyTQf0fkcddNTlCnIy0OHOzqpqTwQdkydbTNkBL1%2BexPCm7nbR3CB7vuE0eso5QWRJv4npsKbAztullnyWllTJG3r%2B5xLqKwYVUZOUu9wHnpXcAcnMJa78RgoPv2GD%2FGys%2FDKH0wpphlOCxmoXqXog%2FtpGqmXEpDfMFHJ6RFMO%2B4xNkGOpYBiE8MWMlzAWsH6EuI3Ma2rpJAy%2Fy71z1ZCmfFd44kEMahc8dCRrUGHJi8RKIx66pi0bMUIRPMGIcamQZ40MKWCBItVl3oEBY%2BAvSGfA%2FY43mgZIuz%2F8lgcJDJKtssCjy1ZeoN%2FutFc0y0EdcMhNBoknSOMlR89DmLVh50vVS%2F9wnUec4IJfSJ%2BaHy991GDlE62j2m6AAw&X-Amz-Signature=7bb5022fd68e5777a401a10979de781fff0ded2809b07af166fab788aef74b13&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ce3213b7bf22fc4e&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TYOH54PO%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T150441Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCtdIHPq4YjOO4jRLnQmsWT%2BquB4ueb0QlfZpY%2BnDo83wIgbWI40AMQTg5jsjrLWkVSpt1CyrDUW7Clil635uMPxk4qlwQIpv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFpXE4cRqdOOOG9W8SrrAynN44k3aSXPcYg9yFYmFHenWjMgN0EOx0Gpnk3UbZnT5OFzA7XhwhuIJHP5px%2FlQlZLhxCFWbyjvaZTJeuQj8oQSQEqyBmOHKOpwYhuqGBYjcQCZrzLm5gR6O8hyC9CgrZLuyulnfVDCC65Bd0ZW3KmUlzhSlv3qYFaFeXBblBWTTWcFoL1MUz3RIz7K0BWbbgWyh9Bs4yaotNPSlIIpWeAV9wkOgY8yhPo2o5XhJfJuKO8OrL11AuGsU6iMX70lIZb6Jigfnkb3h1rPtIQDAne9vMTwDuCTNT1KRJv5KNwPMLqT364klnVMkUDP%2BZGumA%2BbRqZtErs%2FoKGKCQ0f6Z5Y6pMS3QA3czvrSRzHzSgXm%2FPsTaM4A1zkSODal5YzRg3cgSuGlXeoOynjpFnONQ2bR3bMXVHzCTjtk6szZq2DGD%2FVHALX6G3o1hbqEmDoFZpOG%2FSxEYaN6TGPnZ9JzR783u7y342qiKOu4kWOyTQf0fkcddNTlCnIy0OHOzqpqTwQdkydbTNkBL1%2BexPCm7nbR3CB7vuE0eso5QWRJv4npsKbAztullnyWllTJG3r%2B5xLqKwYVUZOUu9wHnpXcAcnMJa78RgoPv2GD%2FGys%2FDKH0wpphlOCxmoXqXog%2FtpGqmXEpDfMFHJ6RFMO%2B4xNkGOpYBiE8MWMlzAWsH6EuI3Ma2rpJAy%2Fy71z1ZCmfFd44kEMahc8dCRrUGHJi8RKIx66pi0bMUIRPMGIcamQZ40MKWCBItVl3oEBY%2BAvSGfA%2FY43mgZIuz%2F8lgcJDJKtssCjy1ZeoN%2FutFc0y0EdcMhNBoknSOMlR89DmLVh50vVS%2F9wnUec4IJfSJ%2BaHy991GDlE62j2m6AAw&X-Amz-Signature=e733c8c2b92451e035e7eda62ded008f2fd8b40bebcf443679b0c3d2e7af3fcc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0128235e36a96731&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665QVSKXJJ%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T150441Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAjEE%2BwCwN07IjC%2FCK2IkXPL7IfemDyjAy0i1lzbaLR5AiAL6Lz1IaYBi%2BIuXPZK9jjpCdvAQSZU5DrtTII3akGOGyqXBAin%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoCG9xKycydrlKcFbKusDCiV08%2FOleI50xLO5wQcvyr5xkhT6KfieB2wzVn2jY3UVlmteu7hydVEwO54b1bMWjgrr%2FWKiBAOVqdzP2KO73nRPXHHKJswM95e5MmcQ4Qd9S7kRbxpqaSnNCSHkbkzr5Y2FmjJRKO%2BkbQbN0tv8CmjZ9DRRvwZEqxlVx82%2BtwT6f2GfmzSpx%2F6Jtah3G45rMeskR02VAEqqF%2FDQskeg%2F7a0YUH05ZwDeb1smPeUs%2B7Qjhlo2zQsgoS3uUemfTHC7jLT1nfa4MmXwoHU73Dt0hke2miGKRjxQNw8%2FGMquN%2BWnvAjr3DGIPtDh7RWrf397YDZUM%2Ffi9zTbu8iobyB1zgVRYNiTZ%2Fz6Ozcw4HySvLmpFuRjwzlkb7jRkb6L3vjWmKe8daojFPKMvtDETD2tcaMAcyQYecBByJ6E8AkMzuYcT%2FyXYmUlE6TiW%2BuiBdlFYMpYbRQ0V%2B0UdTb%2BIgW3XbaH1tg0Uy84AxGmq7vSSGAYYsGYSZgKux46iBz9BzibTEuV55qsAdks7Qi2ouVKPBIV3FCDFYDRmh%2FZEbA7NQ0mged9BdtksadDF%2B6W9Z0462OyQEpWpGZFgWr%2FtzRK87eAva6AYThqy7sBf2ibL%2FT%2FK%2F14tZfavzo2DcQP5Xb5lJwwfLD2sg%2F8NIwsMTE2QY6lwGVi3VqOjZSMxjwKJyK9VtGfxv9kq2fbiAiZbkvjiCVeHVzeB6tn9dpJP3oYp1Uj7fdXYCEaauBULXAl5SvHOn4kcRw7U4xCOO0QMSxOgqrWZLZNfN4ZmzVO%2FdwPwvUzM6JpclbeqHog1mj7EaLqxOeq1EatwC4r58tyY3yqiwP3EYcACI9nGHAIy1ixgoVXmS0W5itCZl5&X-Amz-Signature=1deef5637957e7bd63b6bc6c29459bbaf799a9de0c262a7c04270417fef92e0c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9b38f26d1862ac6c&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665QVSKXJJ%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T150441Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAjEE%2BwCwN07IjC%2FCK2IkXPL7IfemDyjAy0i1lzbaLR5AiAL6Lz1IaYBi%2BIuXPZK9jjpCdvAQSZU5DrtTII3akGOGyqXBAin%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoCG9xKycydrlKcFbKusDCiV08%2FOleI50xLO5wQcvyr5xkhT6KfieB2wzVn2jY3UVlmteu7hydVEwO54b1bMWjgrr%2FWKiBAOVqdzP2KO73nRPXHHKJswM95e5MmcQ4Qd9S7kRbxpqaSnNCSHkbkzr5Y2FmjJRKO%2BkbQbN0tv8CmjZ9DRRvwZEqxlVx82%2BtwT6f2GfmzSpx%2F6Jtah3G45rMeskR02VAEqqF%2FDQskeg%2F7a0YUH05ZwDeb1smPeUs%2B7Qjhlo2zQsgoS3uUemfTHC7jLT1nfa4MmXwoHU73Dt0hke2miGKRjxQNw8%2FGMquN%2BWnvAjr3DGIPtDh7RWrf397YDZUM%2Ffi9zTbu8iobyB1zgVRYNiTZ%2Fz6Ozcw4HySvLmpFuRjwzlkb7jRkb6L3vjWmKe8daojFPKMvtDETD2tcaMAcyQYecBByJ6E8AkMzuYcT%2FyXYmUlE6TiW%2BuiBdlFYMpYbRQ0V%2B0UdTb%2BIgW3XbaH1tg0Uy84AxGmq7vSSGAYYsGYSZgKux46iBz9BzibTEuV55qsAdks7Qi2ouVKPBIV3FCDFYDRmh%2FZEbA7NQ0mged9BdtksadDF%2B6W9Z0462OyQEpWpGZFgWr%2FtzRK87eAva6AYThqy7sBf2ibL%2FT%2FK%2F14tZfavzo2DcQP5Xb5lJwwfLD2sg%2F8NIwsMTE2QY6lwGVi3VqOjZSMxjwKJyK9VtGfxv9kq2fbiAiZbkvjiCVeHVzeB6tn9dpJP3oYp1Uj7fdXYCEaauBULXAl5SvHOn4kcRw7U4xCOO0QMSxOgqrWZLZNfN4ZmzVO%2FdwPwvUzM6JpclbeqHog1mj7EaLqxOeq1EatwC4r58tyY3yqiwP3EYcACI9nGHAIy1ixgoVXmS0W5itCZl5&X-Amz-Signature=c58cec116d0f556e5fec5a9cf710231111ab527d3238c407deee2bf4f79a22e9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=73ad507718b940c0&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665QVSKXJJ%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T150441Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAjEE%2BwCwN07IjC%2FCK2IkXPL7IfemDyjAy0i1lzbaLR5AiAL6Lz1IaYBi%2BIuXPZK9jjpCdvAQSZU5DrtTII3akGOGyqXBAin%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoCG9xKycydrlKcFbKusDCiV08%2FOleI50xLO5wQcvyr5xkhT6KfieB2wzVn2jY3UVlmteu7hydVEwO54b1bMWjgrr%2FWKiBAOVqdzP2KO73nRPXHHKJswM95e5MmcQ4Qd9S7kRbxpqaSnNCSHkbkzr5Y2FmjJRKO%2BkbQbN0tv8CmjZ9DRRvwZEqxlVx82%2BtwT6f2GfmzSpx%2F6Jtah3G45rMeskR02VAEqqF%2FDQskeg%2F7a0YUH05ZwDeb1smPeUs%2B7Qjhlo2zQsgoS3uUemfTHC7jLT1nfa4MmXwoHU73Dt0hke2miGKRjxQNw8%2FGMquN%2BWnvAjr3DGIPtDh7RWrf397YDZUM%2Ffi9zTbu8iobyB1zgVRYNiTZ%2Fz6Ozcw4HySvLmpFuRjwzlkb7jRkb6L3vjWmKe8daojFPKMvtDETD2tcaMAcyQYecBByJ6E8AkMzuYcT%2FyXYmUlE6TiW%2BuiBdlFYMpYbRQ0V%2B0UdTb%2BIgW3XbaH1tg0Uy84AxGmq7vSSGAYYsGYSZgKux46iBz9BzibTEuV55qsAdks7Qi2ouVKPBIV3FCDFYDRmh%2FZEbA7NQ0mged9BdtksadDF%2B6W9Z0462OyQEpWpGZFgWr%2FtzRK87eAva6AYThqy7sBf2ibL%2FT%2FK%2F14tZfavzo2DcQP5Xb5lJwwfLD2sg%2F8NIwsMTE2QY6lwGVi3VqOjZSMxjwKJyK9VtGfxv9kq2fbiAiZbkvjiCVeHVzeB6tn9dpJP3oYp1Uj7fdXYCEaauBULXAl5SvHOn4kcRw7U4xCOO0QMSxOgqrWZLZNfN4ZmzVO%2FdwPwvUzM6JpclbeqHog1mj7EaLqxOeq1EatwC4r58tyY3yqiwP3EYcACI9nGHAIy1ixgoVXmS0W5itCZl5&X-Amz-Signature=6e03d7f68e92d0c4c343e3a0538ee68725c6b3dc90eb072b2a79032183dc82bb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=537d89f5d046a50e&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665QVSKXJJ%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T150441Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAjEE%2BwCwN07IjC%2FCK2IkXPL7IfemDyjAy0i1lzbaLR5AiAL6Lz1IaYBi%2BIuXPZK9jjpCdvAQSZU5DrtTII3akGOGyqXBAin%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoCG9xKycydrlKcFbKusDCiV08%2FOleI50xLO5wQcvyr5xkhT6KfieB2wzVn2jY3UVlmteu7hydVEwO54b1bMWjgrr%2FWKiBAOVqdzP2KO73nRPXHHKJswM95e5MmcQ4Qd9S7kRbxpqaSnNCSHkbkzr5Y2FmjJRKO%2BkbQbN0tv8CmjZ9DRRvwZEqxlVx82%2BtwT6f2GfmzSpx%2F6Jtah3G45rMeskR02VAEqqF%2FDQskeg%2F7a0YUH05ZwDeb1smPeUs%2B7Qjhlo2zQsgoS3uUemfTHC7jLT1nfa4MmXwoHU73Dt0hke2miGKRjxQNw8%2FGMquN%2BWnvAjr3DGIPtDh7RWrf397YDZUM%2Ffi9zTbu8iobyB1zgVRYNiTZ%2Fz6Ozcw4HySvLmpFuRjwzlkb7jRkb6L3vjWmKe8daojFPKMvtDETD2tcaMAcyQYecBByJ6E8AkMzuYcT%2FyXYmUlE6TiW%2BuiBdlFYMpYbRQ0V%2B0UdTb%2BIgW3XbaH1tg0Uy84AxGmq7vSSGAYYsGYSZgKux46iBz9BzibTEuV55qsAdks7Qi2ouVKPBIV3FCDFYDRmh%2FZEbA7NQ0mged9BdtksadDF%2B6W9Z0462OyQEpWpGZFgWr%2FtzRK87eAva6AYThqy7sBf2ibL%2FT%2FK%2F14tZfavzo2DcQP5Xb5lJwwfLD2sg%2F8NIwsMTE2QY6lwGVi3VqOjZSMxjwKJyK9VtGfxv9kq2fbiAiZbkvjiCVeHVzeB6tn9dpJP3oYp1Uj7fdXYCEaauBULXAl5SvHOn4kcRw7U4xCOO0QMSxOgqrWZLZNfN4ZmzVO%2FdwPwvUzM6JpclbeqHog1mj7EaLqxOeq1EatwC4r58tyY3yqiwP3EYcACI9nGHAIy1ixgoVXmS0W5itCZl5&X-Amz-Signature=42f043a0a9543e499bbcfe00c6fee2983d092051800ce5c24f5a27f4e4219f57&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=15e20263b5077980&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664TNKW2SA%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T150442Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIE3e6DAATp1QTO3s%2BLxjcG91UQuYSX71CFd8kKddyJT8AiEA5LrRKLUvdk%2BOrMYguFFMjimDSS6HLYQ1hHG4eZAOQUMqlwQIp%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDA3es7oToGhA8n%2FEOCrrAxxVOAxNftuP0MwdFsq0t6f%2FAMWk9M1GyMdaWrb0Yd7ghsbwztUli8WJ%2BqxtBbZaBn92xuSiNjIpwpT3fq9MenWPhNPQZHvGQnI4xi62EQuh31NAKb0XUZ1HlmBbm7bc9yTngUa6I7bmexwoxuiOYzevihK%2FO9YebMde4sG8VQ5sdfUGcpQA4KIGhI5ruptkVTr6uGEVlBtxvGJSBJo5%2F%2F7MHrQcDbxKV7CXPAuf7K8UYM9OtZ%2BxlQn6EGqg88KutjyPgUWKtPbB84eCgtHHegFlrWi9o2Hknqrhv7J6RnRy97v8qImC164uEvEe9yw28ZLQJ4NFbErcBgpmtKS4tkg%2FIHw06IPzJboDpDBgJq%2B55FWJr6RBtKWKLliQX%2BYo8rVr2%2Bu1tKaYZLE%2BFvcRZHmnxuMJaCsxZ0i2LsFr3VdFcc8p6JhmdRe1WEJjZQY8kX6LcbQ1XrHRwolSX1zDKsJZTiVuDz%2Bn4hCT9WAMBEQxvLI19QFFf3PcYJJNXfvw6SRFJ%2Buw2XPlLVWEUICdol41UY9sbVFz2WG8dGhP%2B%2BSx6CLUpj4wHlk9SUkiOn32f4eR2xuDqdaZrjct2erKmrL2UHrDqmPacG3taZTVgNHESE70vL%2Fk%2B%2Fwi%2FnIcCXRqsivXT36F24U2yhX4MOGrxNkGOpYBr9Z%2BoUrCFtC4JHBIaEWmL0hGCf5cbvBy3Z2gGFaaX%2B8DiaXgNGfpqgP6tNjyP67s2gVsW1h9zBoBFrmaoc6ZAVZ468Q%2FT1O0RcxpT9tyuBQ1xyWASAN3%2Fb0Fp%2BQ0WwAxLcU%2Bo9mxfdXpsTTC77B%2Bbf3l5Guc6IAvEZfOVRRggh5JmOMk3XsKy%2Fg4B0RVMHKJ64WVOc6z&X-Amz-Signature=c70f1e06f26242f7aa084cc88057f7383935190b3f1121d49b0abe98b746defd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=24d6457b95a48547&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664Q4NWWEI%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T150442Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCID4jCNUBP3FTovJUFg3udEQuj3impdfSXmaGPZlQ6cJGAiEA2OqE7Eb05ktLMcLbTq8SkIqicW4jUSgieSxQjxUl3T8qlwQIp%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKY84zsoKzEpzKjY2irrA7hOHkCFkJRG4ce78Phpif6vdCVnWwjMePfu5jPJGzSVuwrYA%2FH6mY%2FstvTA3w7h35aI3hl%2FRPjLilvNxooN8nuwTvvq2nPWuAb8yDaaP56vEQ3cYp02aQw8CwqLw7OoNHKfyyW3qM8h0LrjSuTmrLNiegy2T50pTb7Gz1WrfTE%2B3uqT3X3Sp99rM5GZ%2BSFrK%2Bf5EqdEmOlBqJ1hbWWlyasHDWIq8sY5Y3yEX93TVkxfhR20k3%2FNOOpG6HanVdx9tjJHxtc9luiD9Fwj552SqCDwDkswCkvFzt6w9EVV2xgpPhHhhe40IzdVHUse7mceNJ0wvj2jRNgAYrxHhy2z9CdQpb%2FphWoYCKfHiRJGtGlXRrgDnUjYU4SWgjkpnk%2F%2B1VxXHTB5kQCgICYs6RRY8PRtOmZEqefq0kTcgKkv4tTeqPX1U0SxNcvuNF1UfFQDZ1zDSftIWy4HrVQu72EQC%2F4BJTBcNSN446afe5pIKXpLr7iZUtvEX5RZts06XKNQ2HRrJaJq8ODODWsBD6ZSOkonbL6%2FN6%2BToaw78PbqaAJSNfKK9xUIduRYZOM1jBQeBTdLIcdp9CwwKVSFfU8CFs4LSz%2BEncpPAnIdfViar6y3AYj%2B3hiugGpZcyGyFYeWkmj3MRI9nG%2F%2FKSQYMOLCxNkGOpYBzPFs9QeaM%2FKn%2FsjQ9ZP5jeFEzCBDu7xDo8ldYtsdTubUOliGilsGPsLHOK%2FuTBGLuhH2ulj7zxbK6quvJiwuQkwzpJZYbfW1LSqQ7VxcmK3pa8ZR7Y2suBE12Ypf8hbrfPtHFJou%2BUMgYFAUHNSnQZCwZApxzVP%2FpDgR%2F0ncL7BfwMCd25LpfGEseA8H%2BLrUx%2BTvIEt5&X-Amz-Signature=987f591b1ca9a586716d78226fdf5d01149057c1c5f04125639902b250cca639&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b7916a12435576a5&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664Q4NWWEI%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T150442Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCID4jCNUBP3FTovJUFg3udEQuj3impdfSXmaGPZlQ6cJGAiEA2OqE7Eb05ktLMcLbTq8SkIqicW4jUSgieSxQjxUl3T8qlwQIp%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKY84zsoKzEpzKjY2irrA7hOHkCFkJRG4ce78Phpif6vdCVnWwjMePfu5jPJGzSVuwrYA%2FH6mY%2FstvTA3w7h35aI3hl%2FRPjLilvNxooN8nuwTvvq2nPWuAb8yDaaP56vEQ3cYp02aQw8CwqLw7OoNHKfyyW3qM8h0LrjSuTmrLNiegy2T50pTb7Gz1WrfTE%2B3uqT3X3Sp99rM5GZ%2BSFrK%2Bf5EqdEmOlBqJ1hbWWlyasHDWIq8sY5Y3yEX93TVkxfhR20k3%2FNOOpG6HanVdx9tjJHxtc9luiD9Fwj552SqCDwDkswCkvFzt6w9EVV2xgpPhHhhe40IzdVHUse7mceNJ0wvj2jRNgAYrxHhy2z9CdQpb%2FphWoYCKfHiRJGtGlXRrgDnUjYU4SWgjkpnk%2F%2B1VxXHTB5kQCgICYs6RRY8PRtOmZEqefq0kTcgKkv4tTeqPX1U0SxNcvuNF1UfFQDZ1zDSftIWy4HrVQu72EQC%2F4BJTBcNSN446afe5pIKXpLr7iZUtvEX5RZts06XKNQ2HRrJaJq8ODODWsBD6ZSOkonbL6%2FN6%2BToaw78PbqaAJSNfKK9xUIduRYZOM1jBQeBTdLIcdp9CwwKVSFfU8CFs4LSz%2BEncpPAnIdfViar6y3AYj%2B3hiugGpZcyGyFYeWkmj3MRI9nG%2F%2FKSQYMOLCxNkGOpYBzPFs9QeaM%2FKn%2FsjQ9ZP5jeFEzCBDu7xDo8ldYtsdTubUOliGilsGPsLHOK%2FuTBGLuhH2ulj7zxbK6quvJiwuQkwzpJZYbfW1LSqQ7VxcmK3pa8ZR7Y2suBE12Ypf8hbrfPtHFJou%2BUMgYFAUHNSnQZCwZApxzVP%2FpDgR%2F0ncL7BfwMCd25LpfGEseA8H%2BLrUx%2BTvIEt5&X-Amz-Signature=2fbecd5c365fdae3ab2c499eae617f4811d170637740014c0d856722c16f3e57&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=663f79180a07b057&x-notion-source=api)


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
