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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WNX343NM%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T032858Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIECtXw2QAeCfLhX32ZpmgXFuC6YnYILclO5t8DqbWQbBAiBWCghh%2FSM5HWdh2GNDqTkCLm%2Bvb9To%2Btlfs0SXA8EoWiqIBAiT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNN9FzXqzB2twHrq2KtwDH3AUPkyEqZuPieo13%2F%2BrFSFLhTkD6Vygfgc6%2FyEZAjgsEVl4E7QH9q%2BFG1QCaSB0fkkuoKv8VOp%2Fzdbe%2BhJSySWnjJY8GeaK4VmPIRC%2FHUEqf4%2BiBm4e4EtXURpu0ryL3HskcN16qOTeFWh3DWAYOVL9wPdOpTcIV7om9DoAUL%2BJULOwbdnmuYiLHsFtw6Ng3VSzttvNwMJPKjG7cDbRmvaHkc8TnSOgUBl%2F1gua6hhw9ugcFV2bj83AKm92tIrD4Dd50ClnWAa8re1PlkrFT1O%2FqBzF0SZe6K2Lz0zX8Or3PVD6zNZ%2FRksG8KHdH9XkkYxeVOn0CxAfoqws%2FMEF8h18zPy02u3W3%2BSyr%2BDVx4yGUDyYA6If%2FxfqqKHSFHZscXS31COwOl%2BFc14FzqT0MFJ8MguKQb0DeidaW4oQixhsanNvAGaOt%2BeQ%2BYUfhWFM57iqovDDfaX29qPwUaA7GMtZ2OjIwyKsO6kKLy3wPO7L33BbrxMU%2BSYMrIiL6Q%2F5QRanRbLVnn0O8igHovm0DqMzfbVlDFVamxIJnWsbPH4QzbIgw2snMEMRZ2Uq1AUYsr4oHWo0kCBsdzLjDfYIMllRYKpwV0rEQ%2BGjJK7zUKoFSVw41C%2BKf9JwXuEwv%2FyH2QY6pgFE%2Ba6t6Z097bCBGHdtXkOjZAZP2d93UmuEGiR9BAsDCcCqBL6dT8etQ8YptOK%2BWYMn7wamYdRVC9kRZxvfuSt4U2FwF2aIAsishibn7KaWVPctj5ekF06ifHW4I1Jtxh%2BzHsoM89CTielx8zEESXbqOPjGncfkqknIWqb9dtlJpX5POI0gA0WuxZnskyqEPnm16Fxc9TyQ%2FmcCtucVMkK%2BDGcsU%2FQE&X-Amz-Signature=d92e8ed9fd8f6acf3de4d5228250333be8e858a34c083970becf99c44d397c41&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=196a7030f5e5f621&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WNX343NM%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T032858Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIECtXw2QAeCfLhX32ZpmgXFuC6YnYILclO5t8DqbWQbBAiBWCghh%2FSM5HWdh2GNDqTkCLm%2Bvb9To%2Btlfs0SXA8EoWiqIBAiT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNN9FzXqzB2twHrq2KtwDH3AUPkyEqZuPieo13%2F%2BrFSFLhTkD6Vygfgc6%2FyEZAjgsEVl4E7QH9q%2BFG1QCaSB0fkkuoKv8VOp%2Fzdbe%2BhJSySWnjJY8GeaK4VmPIRC%2FHUEqf4%2BiBm4e4EtXURpu0ryL3HskcN16qOTeFWh3DWAYOVL9wPdOpTcIV7om9DoAUL%2BJULOwbdnmuYiLHsFtw6Ng3VSzttvNwMJPKjG7cDbRmvaHkc8TnSOgUBl%2F1gua6hhw9ugcFV2bj83AKm92tIrD4Dd50ClnWAa8re1PlkrFT1O%2FqBzF0SZe6K2Lz0zX8Or3PVD6zNZ%2FRksG8KHdH9XkkYxeVOn0CxAfoqws%2FMEF8h18zPy02u3W3%2BSyr%2BDVx4yGUDyYA6If%2FxfqqKHSFHZscXS31COwOl%2BFc14FzqT0MFJ8MguKQb0DeidaW4oQixhsanNvAGaOt%2BeQ%2BYUfhWFM57iqovDDfaX29qPwUaA7GMtZ2OjIwyKsO6kKLy3wPO7L33BbrxMU%2BSYMrIiL6Q%2F5QRanRbLVnn0O8igHovm0DqMzfbVlDFVamxIJnWsbPH4QzbIgw2snMEMRZ2Uq1AUYsr4oHWo0kCBsdzLjDfYIMllRYKpwV0rEQ%2BGjJK7zUKoFSVw41C%2BKf9JwXuEwv%2FyH2QY6pgFE%2Ba6t6Z097bCBGHdtXkOjZAZP2d93UmuEGiR9BAsDCcCqBL6dT8etQ8YptOK%2BWYMn7wamYdRVC9kRZxvfuSt4U2FwF2aIAsishibn7KaWVPctj5ekF06ifHW4I1Jtxh%2BzHsoM89CTielx8zEESXbqOPjGncfkqknIWqb9dtlJpX5POI0gA0WuxZnskyqEPnm16Fxc9TyQ%2FmcCtucVMkK%2BDGcsU%2FQE&X-Amz-Signature=82c45aa47ab7d4cfc17053b458e2e53f97b05f8065927474956e716418eb3057&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2a6945e710b6d548&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WNX343NM%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T032858Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIECtXw2QAeCfLhX32ZpmgXFuC6YnYILclO5t8DqbWQbBAiBWCghh%2FSM5HWdh2GNDqTkCLm%2Bvb9To%2Btlfs0SXA8EoWiqIBAiT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNN9FzXqzB2twHrq2KtwDH3AUPkyEqZuPieo13%2F%2BrFSFLhTkD6Vygfgc6%2FyEZAjgsEVl4E7QH9q%2BFG1QCaSB0fkkuoKv8VOp%2Fzdbe%2BhJSySWnjJY8GeaK4VmPIRC%2FHUEqf4%2BiBm4e4EtXURpu0ryL3HskcN16qOTeFWh3DWAYOVL9wPdOpTcIV7om9DoAUL%2BJULOwbdnmuYiLHsFtw6Ng3VSzttvNwMJPKjG7cDbRmvaHkc8TnSOgUBl%2F1gua6hhw9ugcFV2bj83AKm92tIrD4Dd50ClnWAa8re1PlkrFT1O%2FqBzF0SZe6K2Lz0zX8Or3PVD6zNZ%2FRksG8KHdH9XkkYxeVOn0CxAfoqws%2FMEF8h18zPy02u3W3%2BSyr%2BDVx4yGUDyYA6If%2FxfqqKHSFHZscXS31COwOl%2BFc14FzqT0MFJ8MguKQb0DeidaW4oQixhsanNvAGaOt%2BeQ%2BYUfhWFM57iqovDDfaX29qPwUaA7GMtZ2OjIwyKsO6kKLy3wPO7L33BbrxMU%2BSYMrIiL6Q%2F5QRanRbLVnn0O8igHovm0DqMzfbVlDFVamxIJnWsbPH4QzbIgw2snMEMRZ2Uq1AUYsr4oHWo0kCBsdzLjDfYIMllRYKpwV0rEQ%2BGjJK7zUKoFSVw41C%2BKf9JwXuEwv%2FyH2QY6pgFE%2Ba6t6Z097bCBGHdtXkOjZAZP2d93UmuEGiR9BAsDCcCqBL6dT8etQ8YptOK%2BWYMn7wamYdRVC9kRZxvfuSt4U2FwF2aIAsishibn7KaWVPctj5ekF06ifHW4I1Jtxh%2BzHsoM89CTielx8zEESXbqOPjGncfkqknIWqb9dtlJpX5POI0gA0WuxZnskyqEPnm16Fxc9TyQ%2FmcCtucVMkK%2BDGcsU%2FQE&X-Amz-Signature=5d0e74e62a86a395d7fbdf5446995a7d76182cedabde0ca01e4a83f071350fc0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7397ea897ba933ae&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q2JZKE5K%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T032858Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGX82DvmHwT9VTFeRtumJbjq3IJNkGvUI0BhKypxdnApAiB%2Fg0NGLPzjdeTeD1j7dN%2BWJhE56yS58a0IZab56B2XDiqIBAiU%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM7bsdUw%2BFFImPIx%2B0KtwDO6UAiSMMhb5BthuC%2FpPPC4Wcwo%2BdjeFTpbOOXA1IghNU6Iwkf0BMmmQ0rNoYcQQD%2FFnVBcg0pS3bZsYVnygtVs%2FbC4R4uHD4FHtWqzDCAm9Ap70VMxePOdfYR7PtDHcS%2FHPetCuIZPzOyq9uqzoTGLYgzM60pSi3NatzSItkRDX2eST3e6gspX0T5dsbxUnwG%2ByDaJwwPLowrW4vlyNLbPiaaRXugWm8v7B1qgSVgxfk1xVDdMIWV708oJCTM7aiPdVszlcljXcad8kOzkV6%2BOgNU4vu0%2BdYEPCUOhl4vmt693LMSaZk7pnVhDydy3HMCz0J%2BBOuP43LaTo3Ebf%2BjuaC7K53vZ4zqnnzhMRXcc82tayODwIAPDQb7IlCby9E6Az%2F1lTtJ9h4G4gOo1h9%2FaeKVfR%2BT8TQyp%2Bp4C6cs2zZQkpnhpD85TAAdJMfAmeO0CEdvPN987GFBXBjEXgRWw9DGY4kf1kMfQbtDo3Lzi54P78gqnO01B5o8HasNZGNtN4heTFNgaEC9S%2FeBdEP3lLc1laYw0TTY6rmWZDxQV0k3Rzzvoi2fZcgaGiH%2BkhcHPiHVBR%2B8mPhL2WYIpY1jP8sQ29DCR20oGbx4zj1sWVYVfGN0NOFkk9hQmMw5%2FuH2QY6pgGmyUPk4ia2VI%2BKUerdWm%2Fsf5y3rlSAHDTQZSr%2BtwzFcQybg4MkJHPgvuwJkgZn5AJnboWRLyq%2FOT2YtW2sIxquW%2Fduv1TiAl5NTf44Gk1f6HXP5hWxp7sqR8f2regQsmF3t1ro%2FGQpaMaf7v4I37V8peEibEQTgmnh3taZC52su%2FjB7fFCN6%2FThoBegWnfaYtiYdlGxl6GHjGZb1C1lRvOO4lGuQ%2BX&X-Amz-Signature=25d5e89601cc8e34b6aa0ac2659e686c4c5fe872420a49b822f1e71f771abd09&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ca22c196d543d871&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q2JZKE5K%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T032858Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGX82DvmHwT9VTFeRtumJbjq3IJNkGvUI0BhKypxdnApAiB%2Fg0NGLPzjdeTeD1j7dN%2BWJhE56yS58a0IZab56B2XDiqIBAiU%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM7bsdUw%2BFFImPIx%2B0KtwDO6UAiSMMhb5BthuC%2FpPPC4Wcwo%2BdjeFTpbOOXA1IghNU6Iwkf0BMmmQ0rNoYcQQD%2FFnVBcg0pS3bZsYVnygtVs%2FbC4R4uHD4FHtWqzDCAm9Ap70VMxePOdfYR7PtDHcS%2FHPetCuIZPzOyq9uqzoTGLYgzM60pSi3NatzSItkRDX2eST3e6gspX0T5dsbxUnwG%2ByDaJwwPLowrW4vlyNLbPiaaRXugWm8v7B1qgSVgxfk1xVDdMIWV708oJCTM7aiPdVszlcljXcad8kOzkV6%2BOgNU4vu0%2BdYEPCUOhl4vmt693LMSaZk7pnVhDydy3HMCz0J%2BBOuP43LaTo3Ebf%2BjuaC7K53vZ4zqnnzhMRXcc82tayODwIAPDQb7IlCby9E6Az%2F1lTtJ9h4G4gOo1h9%2FaeKVfR%2BT8TQyp%2Bp4C6cs2zZQkpnhpD85TAAdJMfAmeO0CEdvPN987GFBXBjEXgRWw9DGY4kf1kMfQbtDo3Lzi54P78gqnO01B5o8HasNZGNtN4heTFNgaEC9S%2FeBdEP3lLc1laYw0TTY6rmWZDxQV0k3Rzzvoi2fZcgaGiH%2BkhcHPiHVBR%2B8mPhL2WYIpY1jP8sQ29DCR20oGbx4zj1sWVYVfGN0NOFkk9hQmMw5%2FuH2QY6pgGmyUPk4ia2VI%2BKUerdWm%2Fsf5y3rlSAHDTQZSr%2BtwzFcQybg4MkJHPgvuwJkgZn5AJnboWRLyq%2FOT2YtW2sIxquW%2Fduv1TiAl5NTf44Gk1f6HXP5hWxp7sqR8f2regQsmF3t1ro%2FGQpaMaf7v4I37V8peEibEQTgmnh3taZC52su%2FjB7fFCN6%2FThoBegWnfaYtiYdlGxl6GHjGZb1C1lRvOO4lGuQ%2BX&X-Amz-Signature=eb5210b0456df4e06b67ba56bb3e0077dc54485767e83bbd4c7714b9a00426fa&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bb5409db214561a0&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q2JZKE5K%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T032858Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGX82DvmHwT9VTFeRtumJbjq3IJNkGvUI0BhKypxdnApAiB%2Fg0NGLPzjdeTeD1j7dN%2BWJhE56yS58a0IZab56B2XDiqIBAiU%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM7bsdUw%2BFFImPIx%2B0KtwDO6UAiSMMhb5BthuC%2FpPPC4Wcwo%2BdjeFTpbOOXA1IghNU6Iwkf0BMmmQ0rNoYcQQD%2FFnVBcg0pS3bZsYVnygtVs%2FbC4R4uHD4FHtWqzDCAm9Ap70VMxePOdfYR7PtDHcS%2FHPetCuIZPzOyq9uqzoTGLYgzM60pSi3NatzSItkRDX2eST3e6gspX0T5dsbxUnwG%2ByDaJwwPLowrW4vlyNLbPiaaRXugWm8v7B1qgSVgxfk1xVDdMIWV708oJCTM7aiPdVszlcljXcad8kOzkV6%2BOgNU4vu0%2BdYEPCUOhl4vmt693LMSaZk7pnVhDydy3HMCz0J%2BBOuP43LaTo3Ebf%2BjuaC7K53vZ4zqnnzhMRXcc82tayODwIAPDQb7IlCby9E6Az%2F1lTtJ9h4G4gOo1h9%2FaeKVfR%2BT8TQyp%2Bp4C6cs2zZQkpnhpD85TAAdJMfAmeO0CEdvPN987GFBXBjEXgRWw9DGY4kf1kMfQbtDo3Lzi54P78gqnO01B5o8HasNZGNtN4heTFNgaEC9S%2FeBdEP3lLc1laYw0TTY6rmWZDxQV0k3Rzzvoi2fZcgaGiH%2BkhcHPiHVBR%2B8mPhL2WYIpY1jP8sQ29DCR20oGbx4zj1sWVYVfGN0NOFkk9hQmMw5%2FuH2QY6pgGmyUPk4ia2VI%2BKUerdWm%2Fsf5y3rlSAHDTQZSr%2BtwzFcQybg4MkJHPgvuwJkgZn5AJnboWRLyq%2FOT2YtW2sIxquW%2Fduv1TiAl5NTf44Gk1f6HXP5hWxp7sqR8f2regQsmF3t1ro%2FGQpaMaf7v4I37V8peEibEQTgmnh3taZC52su%2FjB7fFCN6%2FThoBegWnfaYtiYdlGxl6GHjGZb1C1lRvOO4lGuQ%2BX&X-Amz-Signature=0166dcfa533f6d2f4d5eb711ccb3e3b44f36c6cf6bd2d74ffe21db1c879a488e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0d2732de4a5b9964&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q2JZKE5K%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T032858Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGX82DvmHwT9VTFeRtumJbjq3IJNkGvUI0BhKypxdnApAiB%2Fg0NGLPzjdeTeD1j7dN%2BWJhE56yS58a0IZab56B2XDiqIBAiU%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM7bsdUw%2BFFImPIx%2B0KtwDO6UAiSMMhb5BthuC%2FpPPC4Wcwo%2BdjeFTpbOOXA1IghNU6Iwkf0BMmmQ0rNoYcQQD%2FFnVBcg0pS3bZsYVnygtVs%2FbC4R4uHD4FHtWqzDCAm9Ap70VMxePOdfYR7PtDHcS%2FHPetCuIZPzOyq9uqzoTGLYgzM60pSi3NatzSItkRDX2eST3e6gspX0T5dsbxUnwG%2ByDaJwwPLowrW4vlyNLbPiaaRXugWm8v7B1qgSVgxfk1xVDdMIWV708oJCTM7aiPdVszlcljXcad8kOzkV6%2BOgNU4vu0%2BdYEPCUOhl4vmt693LMSaZk7pnVhDydy3HMCz0J%2BBOuP43LaTo3Ebf%2BjuaC7K53vZ4zqnnzhMRXcc82tayODwIAPDQb7IlCby9E6Az%2F1lTtJ9h4G4gOo1h9%2FaeKVfR%2BT8TQyp%2Bp4C6cs2zZQkpnhpD85TAAdJMfAmeO0CEdvPN987GFBXBjEXgRWw9DGY4kf1kMfQbtDo3Lzi54P78gqnO01B5o8HasNZGNtN4heTFNgaEC9S%2FeBdEP3lLc1laYw0TTY6rmWZDxQV0k3Rzzvoi2fZcgaGiH%2BkhcHPiHVBR%2B8mPhL2WYIpY1jP8sQ29DCR20oGbx4zj1sWVYVfGN0NOFkk9hQmMw5%2FuH2QY6pgGmyUPk4ia2VI%2BKUerdWm%2Fsf5y3rlSAHDTQZSr%2BtwzFcQybg4MkJHPgvuwJkgZn5AJnboWRLyq%2FOT2YtW2sIxquW%2Fduv1TiAl5NTf44Gk1f6HXP5hWxp7sqR8f2regQsmF3t1ro%2FGQpaMaf7v4I37V8peEibEQTgmnh3taZC52su%2FjB7fFCN6%2FThoBegWnfaYtiYdlGxl6GHjGZb1C1lRvOO4lGuQ%2BX&X-Amz-Signature=cf7d3154c39354f2a1db5496943704d1331794e2cc747e0b13867eecc975aeff&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=073aa1f33a28ff09&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663SZSQYYR%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T032859Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDPW5cnYJ9ZQaMa2jChrdJmGwYs%2Bw7GpMoLqFAsO2FezgIhALlLxM8Do5TMDzIiMtQCtW6vadYElfEbcLCKi6l5AaF%2BKogECJT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwLHdHoB3axzmv%2Bz6oq3AO3GtWujCSaD5bRGOJ8BbWQgoqQJvKNIv8QdKoHkAMub531y%2BezWH4hqmOXIdWYF3hUVjtBCoU0maK7%2FrPCXtkP0LttxH%2FQs7C6f0D6DafS2dolaisjL4uEyoQM6SA18RdDTdS7pnN45GgbPTzdS1i3lVpEo%2Ftv%2FeSo9nlMQz3hHu37biYzaYtLezuuVqgoctFkLPxaM%2Bf6kvxkfzdpNLmp1n%2FH7AscR7bmPLrDS9eCUNqLRrJJTXazQPSrD9C7orpRwClkycke1lUHC1wcsJArPRxc7X3fhyx8MehBxaSPfaiDzjEOwdWTIzco%2BkGDUcJdoPf8%2FC5u0t1Ma9o%2BQ7gXSPBfbnea8AjgjFIraBG%2FZUwSle7a%2BGCWpOSY0doqde0exsF0%2F7iqyX8f4HZezsXM2%2FnbAZfHeDQ194u4qZrZ91SFSWM6bwLqshoe49v8ZG6ZHOwBuwGUTU1YWRsBMm0aDMM0Ry4W3BLGUXmC7kF8HxfuXPobK6Z9h5vDq8iMktT18RwQnQ3Gzgj3oLhEkFJMCYU9Mnp675%2FOP3XqDnPRjgdDF30%2Bk2%2F2hCrMZ%2FmQft1hG%2F3V1ifSAx%2B728JPbDCMhKrZWVnEJ4ys%2BOr%2FENB5k%2BWbgz6Z1K2E5GYbFzCU9YfZBjqkAXMsllFkXTOktD%2BmoVqWPBdbAndnYBZIGBiqzRxSXSNoF8RWytJ3L8kfxBKgP2ZwEyXYEbQrrI1uxP1YHwVB0Y7x776r5Q1BtGhoQjxWQD%2BqxDLKVHU0IlABsp8rxLJhUq5NuSgoEoaja8%2FC0M2ePIV28UUFG8iIwEw2R%2FL1HKIFQUo5GDbTrzEcYHzQ05DmS5hZEWtPN0zhHzWygCwBWDmp7TQV&X-Amz-Signature=6397a52ba8c208feb51543e37b58fc09a6db727b0179e57df6bba07028744c2f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=87628b2a1ff84e8b&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46666KDFT3U%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T032859Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCdwTJ7muJXywLY7N4P8SfUaXs5eUmH6EiHe1sZmnYpowIhAOumB%2BsQsrnK78aGHwfJW1vSjw19BnMWAisRda%2FQWitgKogECJP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyNks9nrrlFNVtgFiQq3AN%2FuQ%2BApUS%2BMQAX3kljqUpr7uemj2tsqlUI9Ezf8zNVYAhqh617ot1%2BmnhS4ranVfNunDftYX7FFwFmgn9F2BrdG2TVZgEG4O674vpAHx2woFcpEB7qRC06tfG4ScBlYA5OWoWQGF6l6p7ZVxQvm6y%2BzeAMK3Cq835zmTCvjqdE6EUYby3s6%2FCvW06AI8SBy9cYCLhtgHmImJYr27%2BCzBCP%2BSwlDGuav5Qm6vVNHVe4L7liugJbIhVqvQ6V1D486PDsrL7sWSSGl1NVWg7FBa0EvTohpV8aa7MjaSHj%2Fu6DLsGc%2F9cnmgqHmB8AZQDdfAT0wHtCJjk89LCzaLBQq6rHzAOtfBPU7AnLEXKwN7qrnhV0hN%2FLPCDzFrQNUbHYvycrfZpD%2BRDvKhNNL0jasPdMXwa2p2jqHhdcTts4GF8I1Rq5cdPbGqxdP5H%2Bxk9FkLVamo5JZsB%2Beq1ADC2fstRSHnvUGui6NEBL5vQd43ImIV%2BlRqj%2FCQ%2BfE5coGgX8QG0bZkX5DDm9xUydnKsX4REIJBhP%2Bqa5ii0m7fIo6BI9s7dxeU3uA3wTmfFjW%2B6jlJeth8OABigtLK30KE7LI0FzFoGAhmlfezAXixVigAa7xEytIC2SzBGQ93ajDTC194fZBjqkAZtuM9jP%2BNyKhsAn%2FiKLq1IzTI%2FOowe0wnPtCW1lQoiOVQr%2Fp8DHyoRT9uW%2BChJfp3q6H241EHoZ4D5k24WfzKM0AmrKHWqbDiIon31IZdwTdZcE4F8OhJgcaCaaAbTIgAjPYN273XllVn6XoXoZnJs2%2FMDipivYd7fip4aktvTwKFAqOWcBzBv6i%2FGG2nG67O6Sr0m7fFoP%2FVp3nIbb6novbeFs&X-Amz-Signature=b22eb0cf30078dbd4da2ece825124199a9efe57fc0b9fa8403d21ac4539c838a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fd7b8310a941d05a&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46666KDFT3U%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T032859Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCdwTJ7muJXywLY7N4P8SfUaXs5eUmH6EiHe1sZmnYpowIhAOumB%2BsQsrnK78aGHwfJW1vSjw19BnMWAisRda%2FQWitgKogECJP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyNks9nrrlFNVtgFiQq3AN%2FuQ%2BApUS%2BMQAX3kljqUpr7uemj2tsqlUI9Ezf8zNVYAhqh617ot1%2BmnhS4ranVfNunDftYX7FFwFmgn9F2BrdG2TVZgEG4O674vpAHx2woFcpEB7qRC06tfG4ScBlYA5OWoWQGF6l6p7ZVxQvm6y%2BzeAMK3Cq835zmTCvjqdE6EUYby3s6%2FCvW06AI8SBy9cYCLhtgHmImJYr27%2BCzBCP%2BSwlDGuav5Qm6vVNHVe4L7liugJbIhVqvQ6V1D486PDsrL7sWSSGl1NVWg7FBa0EvTohpV8aa7MjaSHj%2Fu6DLsGc%2F9cnmgqHmB8AZQDdfAT0wHtCJjk89LCzaLBQq6rHzAOtfBPU7AnLEXKwN7qrnhV0hN%2FLPCDzFrQNUbHYvycrfZpD%2BRDvKhNNL0jasPdMXwa2p2jqHhdcTts4GF8I1Rq5cdPbGqxdP5H%2Bxk9FkLVamo5JZsB%2Beq1ADC2fstRSHnvUGui6NEBL5vQd43ImIV%2BlRqj%2FCQ%2BfE5coGgX8QG0bZkX5DDm9xUydnKsX4REIJBhP%2Bqa5ii0m7fIo6BI9s7dxeU3uA3wTmfFjW%2B6jlJeth8OABigtLK30KE7LI0FzFoGAhmlfezAXixVigAa7xEytIC2SzBGQ93ajDTC194fZBjqkAZtuM9jP%2BNyKhsAn%2FiKLq1IzTI%2FOowe0wnPtCW1lQoiOVQr%2Fp8DHyoRT9uW%2BChJfp3q6H241EHoZ4D5k24WfzKM0AmrKHWqbDiIon31IZdwTdZcE4F8OhJgcaCaaAbTIgAjPYN273XllVn6XoXoZnJs2%2FMDipivYd7fip4aktvTwKFAqOWcBzBv6i%2FGG2nG67O6Sr0m7fFoP%2FVp3nIbb6novbeFs&X-Amz-Signature=f85075d876a25e98afb1f78d74f83f377dc44014bf87b9d3e8b171e0c6e37f09&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e6cd679188b08af8&x-notion-source=api)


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
