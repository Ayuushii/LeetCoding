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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TYI5RVGH%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T152841Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCMoKvXMuXOEj0DJe5zfiYqHtwFBjsh0GUe4Kx6IbUlNQIhAJi6IPP8GlcS9S%2F4Ev82CUNsSKcyg%2B5cBau2eLIQtltHKo4ECHQQABoMNjM3NDIzMTgzODA1Igx9E5XMF2Sezy7q1a0q6wPQrg3zQLAMdb%2FdVaQrzvpe%2Fa98e%2BanCyHmK46OYulngbImkZiaN%2BPVXE5TBfWwWmHCBeNDnstg0rvYr6ropSCc%2FvAc96EiZ2qy665BJbfhHeu%2BiraDLrqbTKQurtjUU3h3W2ricomKkeRRZ2%2BwNTeOGs6Jbxm45NN1kCzID9NtOkH8BXuE08%2F1LZ5yvkEv0Ow%2BB%2FZyWmqJIgOMfViqOTO3SMqIOBarPxQOL6rT9MbWSi5rc2s8xO6H9MKJO2U%2FkjfnuMWMQdKd%2FUdQus6SLxWhYJYizM1EIaP3z30KH23L1ddseihsYSYCZlQ1TRx5k%2FhSmsICh4bG%2FK9Ha6fc8WEPHuvTThZ82AqsBJXFNa72dMksit5HNaaD7HuszeucqCy%2BARpwNZ7kPWBljG6nrcgp6t2RMYphVhxENQP2HT6IVWl9dlIt65R%2FkWPVoe8jQDUShvqNavZ6NhaYzwjT0QXdWxJZ%2BvDyLjsMpLix8Y0%2F5IoT2IBXbDOTfEhjTlqITKWNZ%2FIE305WKR%2B99F2aoWugUrSlaIf%2BmmZDKFP6nN4Xr6yIR1fzeIfeFaBiOflzbJ58uJDbph5t3zFqIdwC3d0TqgZZsAKm8uZ1STtVDchzXRQZvLCa%2FYuY44B9stEA%2FyR%2FyR4L8ujOK3Mv8jD5lLnZBjqVAaUS1TuSjj%2FZC%2FBqlC%2BRwuI9FVpzBlRjJ4CKpYoKzACh5Ze3rAwEI07SlkK1%2BMPnHxzKPloUqG2V2LnyOqvl26kgibOK0QE7EeYF19d7%2BrRJ88zs%2FCaCADeRbMA1UtASBa5xtIhY78NzCUauE0bUUR1XB2xArVw5iAb41%2Bk5zqChx0PGYqUXdaY3k2bpxaD5UWISsFyI&X-Amz-Signature=a52ea735878fe6aacac6c410ce732a809dc3ca6a17822b8a82ca0ca1f6608d10&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=75555f4536eb62ad&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TYI5RVGH%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T152841Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCMoKvXMuXOEj0DJe5zfiYqHtwFBjsh0GUe4Kx6IbUlNQIhAJi6IPP8GlcS9S%2F4Ev82CUNsSKcyg%2B5cBau2eLIQtltHKo4ECHQQABoMNjM3NDIzMTgzODA1Igx9E5XMF2Sezy7q1a0q6wPQrg3zQLAMdb%2FdVaQrzvpe%2Fa98e%2BanCyHmK46OYulngbImkZiaN%2BPVXE5TBfWwWmHCBeNDnstg0rvYr6ropSCc%2FvAc96EiZ2qy665BJbfhHeu%2BiraDLrqbTKQurtjUU3h3W2ricomKkeRRZ2%2BwNTeOGs6Jbxm45NN1kCzID9NtOkH8BXuE08%2F1LZ5yvkEv0Ow%2BB%2FZyWmqJIgOMfViqOTO3SMqIOBarPxQOL6rT9MbWSi5rc2s8xO6H9MKJO2U%2FkjfnuMWMQdKd%2FUdQus6SLxWhYJYizM1EIaP3z30KH23L1ddseihsYSYCZlQ1TRx5k%2FhSmsICh4bG%2FK9Ha6fc8WEPHuvTThZ82AqsBJXFNa72dMksit5HNaaD7HuszeucqCy%2BARpwNZ7kPWBljG6nrcgp6t2RMYphVhxENQP2HT6IVWl9dlIt65R%2FkWPVoe8jQDUShvqNavZ6NhaYzwjT0QXdWxJZ%2BvDyLjsMpLix8Y0%2F5IoT2IBXbDOTfEhjTlqITKWNZ%2FIE305WKR%2B99F2aoWugUrSlaIf%2BmmZDKFP6nN4Xr6yIR1fzeIfeFaBiOflzbJ58uJDbph5t3zFqIdwC3d0TqgZZsAKm8uZ1STtVDchzXRQZvLCa%2FYuY44B9stEA%2FyR%2FyR4L8ujOK3Mv8jD5lLnZBjqVAaUS1TuSjj%2FZC%2FBqlC%2BRwuI9FVpzBlRjJ4CKpYoKzACh5Ze3rAwEI07SlkK1%2BMPnHxzKPloUqG2V2LnyOqvl26kgibOK0QE7EeYF19d7%2BrRJ88zs%2FCaCADeRbMA1UtASBa5xtIhY78NzCUauE0bUUR1XB2xArVw5iAb41%2Bk5zqChx0PGYqUXdaY3k2bpxaD5UWISsFyI&X-Amz-Signature=31535053c77ba1c5257c345f97a8c08b72aa3bc78daf65496a637b1fe9a56ed9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=911a4f78bba285e4&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TYI5RVGH%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T152841Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCMoKvXMuXOEj0DJe5zfiYqHtwFBjsh0GUe4Kx6IbUlNQIhAJi6IPP8GlcS9S%2F4Ev82CUNsSKcyg%2B5cBau2eLIQtltHKo4ECHQQABoMNjM3NDIzMTgzODA1Igx9E5XMF2Sezy7q1a0q6wPQrg3zQLAMdb%2FdVaQrzvpe%2Fa98e%2BanCyHmK46OYulngbImkZiaN%2BPVXE5TBfWwWmHCBeNDnstg0rvYr6ropSCc%2FvAc96EiZ2qy665BJbfhHeu%2BiraDLrqbTKQurtjUU3h3W2ricomKkeRRZ2%2BwNTeOGs6Jbxm45NN1kCzID9NtOkH8BXuE08%2F1LZ5yvkEv0Ow%2BB%2FZyWmqJIgOMfViqOTO3SMqIOBarPxQOL6rT9MbWSi5rc2s8xO6H9MKJO2U%2FkjfnuMWMQdKd%2FUdQus6SLxWhYJYizM1EIaP3z30KH23L1ddseihsYSYCZlQ1TRx5k%2FhSmsICh4bG%2FK9Ha6fc8WEPHuvTThZ82AqsBJXFNa72dMksit5HNaaD7HuszeucqCy%2BARpwNZ7kPWBljG6nrcgp6t2RMYphVhxENQP2HT6IVWl9dlIt65R%2FkWPVoe8jQDUShvqNavZ6NhaYzwjT0QXdWxJZ%2BvDyLjsMpLix8Y0%2F5IoT2IBXbDOTfEhjTlqITKWNZ%2FIE305WKR%2B99F2aoWugUrSlaIf%2BmmZDKFP6nN4Xr6yIR1fzeIfeFaBiOflzbJ58uJDbph5t3zFqIdwC3d0TqgZZsAKm8uZ1STtVDchzXRQZvLCa%2FYuY44B9stEA%2FyR%2FyR4L8ujOK3Mv8jD5lLnZBjqVAaUS1TuSjj%2FZC%2FBqlC%2BRwuI9FVpzBlRjJ4CKpYoKzACh5Ze3rAwEI07SlkK1%2BMPnHxzKPloUqG2V2LnyOqvl26kgibOK0QE7EeYF19d7%2BrRJ88zs%2FCaCADeRbMA1UtASBa5xtIhY78NzCUauE0bUUR1XB2xArVw5iAb41%2Bk5zqChx0PGYqUXdaY3k2bpxaD5UWISsFyI&X-Amz-Signature=fa9657d6837c7443e8968bbec41e5103c9085ac68d222eb99383892455931b7d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0494990721124000&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R4KU7OA6%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T152841Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCvRpz1kl35xw00ghWNxEZy%2BNcH%2F6oOPsk9MutJ3Ne45wIgNaYszR%2BPYPxljK1GIOsGiDaXP7o44vyVFhW%2BFrYwKDcqjgQIcxAAGgw2Mzc0MjMxODM4MDUiDIFFximqS26BeZnWzSrrA%2BG2SL3aBJBL61Rk%2BsBv2uObXxioiaLnskq%2FS%2BT1t3y1aP0IkrEuIvW8EJFyAp6v4rB3K4kIYEQ%2BBNvvzhMvR5LSgdNEvPHfHDxuE7UjDcvmJDjgbdsKprowuuFIs7qlxIp5OYpWUsJ4R7Dw%2FaQ%2FB1F8ECgNnPMnR%2FVsb6JLWnhbc6gyZch3Wv1jKvzi%2BAagNZthBk0pjIcA5QHdAkmhGna1HvJPb57kB%2FntOqJGeErm9z6HbAZ%2BScMrojNTZVQPMUkrYjr%2FMzOiZTZT%2BYK%2BeNXqufN2khv9wv4jS%2B9bJu%2FDtABRO6NkqbNJ9FdooPFnzhFuU89%2BZz4EbvMIbZzTmxnDviTy0ZEfTsNy2g5tC3Z%2Bgo%2BWag52Nxvytu5rXTO9Tyr1F9yalxLoCBkliPtDKwgkEWK2lwh5OZFQSlJmxUKCEqcIn%2FjgJIf5HHY4XCXRtR0r7mHb60CpmQRNm8db0vDaXP8KvAfujZr3UzFx0GdSDZGMbuJpD%2Be%2BTA0uXugVuBNjyuQPY%2FKe0Ju%2F4rNyJyU%2F0odBvQy5UPdNUJrpNeYRxCc4bEfliVFpUAGkAXFZ%2FmeEc%2B0RkL16s4gh4iJuqlasdm%2B2LECWqdgYLWJfMesqWJRQwfI7KU4zwykX6qsQa49gWbM1CBO5QSx%2BMM%2BXudkGOpYBh4GjyDCLoPr9bcPZp%2FJ82YkmHvDO9qAbzRnEL1cK9xBIhnblardmzw7JxqW5wITpKvaSGo0U8MYljQL1ljetwJiaFiGIZMjopX2WrhcMU9EriyzYskXe3ja0wQ0otNUD2wm%2BJTtr3zSrP5KCpJIOhPfOSQKFmasOOf7P8YrXxXMCK9YpGtApwylW%2F%2BiewK9tKJzr02W0&X-Amz-Signature=a7df0773055f59e660a58245cd93381de6f018d93a3ce0f7e8538f5a6dc313fa&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a7c00c3c5ff69817&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R4KU7OA6%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T152841Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCvRpz1kl35xw00ghWNxEZy%2BNcH%2F6oOPsk9MutJ3Ne45wIgNaYszR%2BPYPxljK1GIOsGiDaXP7o44vyVFhW%2BFrYwKDcqjgQIcxAAGgw2Mzc0MjMxODM4MDUiDIFFximqS26BeZnWzSrrA%2BG2SL3aBJBL61Rk%2BsBv2uObXxioiaLnskq%2FS%2BT1t3y1aP0IkrEuIvW8EJFyAp6v4rB3K4kIYEQ%2BBNvvzhMvR5LSgdNEvPHfHDxuE7UjDcvmJDjgbdsKprowuuFIs7qlxIp5OYpWUsJ4R7Dw%2FaQ%2FB1F8ECgNnPMnR%2FVsb6JLWnhbc6gyZch3Wv1jKvzi%2BAagNZthBk0pjIcA5QHdAkmhGna1HvJPb57kB%2FntOqJGeErm9z6HbAZ%2BScMrojNTZVQPMUkrYjr%2FMzOiZTZT%2BYK%2BeNXqufN2khv9wv4jS%2B9bJu%2FDtABRO6NkqbNJ9FdooPFnzhFuU89%2BZz4EbvMIbZzTmxnDviTy0ZEfTsNy2g5tC3Z%2Bgo%2BWag52Nxvytu5rXTO9Tyr1F9yalxLoCBkliPtDKwgkEWK2lwh5OZFQSlJmxUKCEqcIn%2FjgJIf5HHY4XCXRtR0r7mHb60CpmQRNm8db0vDaXP8KvAfujZr3UzFx0GdSDZGMbuJpD%2Be%2BTA0uXugVuBNjyuQPY%2FKe0Ju%2F4rNyJyU%2F0odBvQy5UPdNUJrpNeYRxCc4bEfliVFpUAGkAXFZ%2FmeEc%2B0RkL16s4gh4iJuqlasdm%2B2LECWqdgYLWJfMesqWJRQwfI7KU4zwykX6qsQa49gWbM1CBO5QSx%2BMM%2BXudkGOpYBh4GjyDCLoPr9bcPZp%2FJ82YkmHvDO9qAbzRnEL1cK9xBIhnblardmzw7JxqW5wITpKvaSGo0U8MYljQL1ljetwJiaFiGIZMjopX2WrhcMU9EriyzYskXe3ja0wQ0otNUD2wm%2BJTtr3zSrP5KCpJIOhPfOSQKFmasOOf7P8YrXxXMCK9YpGtApwylW%2F%2BiewK9tKJzr02W0&X-Amz-Signature=614f736c7bfdc0569b6483d0e12a5095faf49414f7fd4a16ba92076d949dba08&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3a8091ebd9e915f7&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R4KU7OA6%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T152841Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCvRpz1kl35xw00ghWNxEZy%2BNcH%2F6oOPsk9MutJ3Ne45wIgNaYszR%2BPYPxljK1GIOsGiDaXP7o44vyVFhW%2BFrYwKDcqjgQIcxAAGgw2Mzc0MjMxODM4MDUiDIFFximqS26BeZnWzSrrA%2BG2SL3aBJBL61Rk%2BsBv2uObXxioiaLnskq%2FS%2BT1t3y1aP0IkrEuIvW8EJFyAp6v4rB3K4kIYEQ%2BBNvvzhMvR5LSgdNEvPHfHDxuE7UjDcvmJDjgbdsKprowuuFIs7qlxIp5OYpWUsJ4R7Dw%2FaQ%2FB1F8ECgNnPMnR%2FVsb6JLWnhbc6gyZch3Wv1jKvzi%2BAagNZthBk0pjIcA5QHdAkmhGna1HvJPb57kB%2FntOqJGeErm9z6HbAZ%2BScMrojNTZVQPMUkrYjr%2FMzOiZTZT%2BYK%2BeNXqufN2khv9wv4jS%2B9bJu%2FDtABRO6NkqbNJ9FdooPFnzhFuU89%2BZz4EbvMIbZzTmxnDviTy0ZEfTsNy2g5tC3Z%2Bgo%2BWag52Nxvytu5rXTO9Tyr1F9yalxLoCBkliPtDKwgkEWK2lwh5OZFQSlJmxUKCEqcIn%2FjgJIf5HHY4XCXRtR0r7mHb60CpmQRNm8db0vDaXP8KvAfujZr3UzFx0GdSDZGMbuJpD%2Be%2BTA0uXugVuBNjyuQPY%2FKe0Ju%2F4rNyJyU%2F0odBvQy5UPdNUJrpNeYRxCc4bEfliVFpUAGkAXFZ%2FmeEc%2B0RkL16s4gh4iJuqlasdm%2B2LECWqdgYLWJfMesqWJRQwfI7KU4zwykX6qsQa49gWbM1CBO5QSx%2BMM%2BXudkGOpYBh4GjyDCLoPr9bcPZp%2FJ82YkmHvDO9qAbzRnEL1cK9xBIhnblardmzw7JxqW5wITpKvaSGo0U8MYljQL1ljetwJiaFiGIZMjopX2WrhcMU9EriyzYskXe3ja0wQ0otNUD2wm%2BJTtr3zSrP5KCpJIOhPfOSQKFmasOOf7P8YrXxXMCK9YpGtApwylW%2F%2BiewK9tKJzr02W0&X-Amz-Signature=44a3a3d3464dc91b2cf6c6ce29f98a5d701d4dc98a9cfe81312f59e08a980399&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7eb69df3ee2dc3ec&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R4KU7OA6%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T152841Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCvRpz1kl35xw00ghWNxEZy%2BNcH%2F6oOPsk9MutJ3Ne45wIgNaYszR%2BPYPxljK1GIOsGiDaXP7o44vyVFhW%2BFrYwKDcqjgQIcxAAGgw2Mzc0MjMxODM4MDUiDIFFximqS26BeZnWzSrrA%2BG2SL3aBJBL61Rk%2BsBv2uObXxioiaLnskq%2FS%2BT1t3y1aP0IkrEuIvW8EJFyAp6v4rB3K4kIYEQ%2BBNvvzhMvR5LSgdNEvPHfHDxuE7UjDcvmJDjgbdsKprowuuFIs7qlxIp5OYpWUsJ4R7Dw%2FaQ%2FB1F8ECgNnPMnR%2FVsb6JLWnhbc6gyZch3Wv1jKvzi%2BAagNZthBk0pjIcA5QHdAkmhGna1HvJPb57kB%2FntOqJGeErm9z6HbAZ%2BScMrojNTZVQPMUkrYjr%2FMzOiZTZT%2BYK%2BeNXqufN2khv9wv4jS%2B9bJu%2FDtABRO6NkqbNJ9FdooPFnzhFuU89%2BZz4EbvMIbZzTmxnDviTy0ZEfTsNy2g5tC3Z%2Bgo%2BWag52Nxvytu5rXTO9Tyr1F9yalxLoCBkliPtDKwgkEWK2lwh5OZFQSlJmxUKCEqcIn%2FjgJIf5HHY4XCXRtR0r7mHb60CpmQRNm8db0vDaXP8KvAfujZr3UzFx0GdSDZGMbuJpD%2Be%2BTA0uXugVuBNjyuQPY%2FKe0Ju%2F4rNyJyU%2F0odBvQy5UPdNUJrpNeYRxCc4bEfliVFpUAGkAXFZ%2FmeEc%2B0RkL16s4gh4iJuqlasdm%2B2LECWqdgYLWJfMesqWJRQwfI7KU4zwykX6qsQa49gWbM1CBO5QSx%2BMM%2BXudkGOpYBh4GjyDCLoPr9bcPZp%2FJ82YkmHvDO9qAbzRnEL1cK9xBIhnblardmzw7JxqW5wITpKvaSGo0U8MYljQL1ljetwJiaFiGIZMjopX2WrhcMU9EriyzYskXe3ja0wQ0otNUD2wm%2BJTtr3zSrP5KCpJIOhPfOSQKFmasOOf7P8YrXxXMCK9YpGtApwylW%2F%2BiewK9tKJzr02W0&X-Amz-Signature=fa1537835ca7c70c72f7aac5361351e6445415d485712f70bec5d896556b9ca9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f367b9e6ea5d41d2&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZXDFBLCQ%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T152842Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICYyHQec9VYn9yT5uq%2B8%2FVnloCMr1FowMUDiyAOyCH%2FxAiAzxVmdC%2B55AQwyAqD7JqtVsRDNkhp7jVVX22QyyG4i5SqOBAhzEAAaDDYzNzQyMzE4MzgwNSIMLpD8nmUchIaa5HdSKusDAA5xCF%2F6ZdyhUbCPB6F9Yj4scTDICK8mxSUTbjced7r%2BtYz6v9A2z7ltdbxbq7coOsk1v8qALDooEGpp2EqJ6YF2tqiySPlmIy0CfFSKv1A2P5nrtKxAeE5aE5Dz%2BBUKWQX1AVLBrTDymEtuoYouOtpfg%2FIbHzFpSd3QnJp5P2SzXaxALQxhv2f4er%2Barj74f%2BpXnXP2M3mQ%2Bi5bmlsf91vs90exhmvL5qKbadf0XAOWAAzC6znxCcE0MlwBQkxR6y57JwITe54jqQyYgqYkSfOnOO%2FOOjpfqxwzeUtAUjnVQh9xGYNzS9UqVi8MYGMyIoDwbs2Wi2izsi62pE4%2BUN4tdg20dBOlMBvIwnC%2FZAn5GxPKlUPYx3kteKGLZphi4Tb%2BVq54bD1h8vkx%2B5S81q9UlydH06xxRXerpWretnaVbgo1I7RPkdT56x9HB23Fv61GcRP6CWFGKJ3hWTD2owIanH3ZOwUGjmeH1eJ5eDqL8obZy0kJaI228H%2Fma6lFHVmTRCinvG6p4%2FzrqXBgymzCGYUUcQLoSxn8zO7FU1RhD0bIyT0bBe2ft9lhstWStBZNnnBK0aN18u6uSBHOJyUWelTsv4%2BtFvXyvTZrcoztcnIb1yDrzpur%2Bp5d6XZZZeRaVm6USWKhs9AwqJC52QY6lwELMdKXfGFUGtt%2B7%2F%2FyiYYKug%2FOIAiPpA9hnp%2FxEKzYhYPnky2UTXxMZXBlol9oDvgOl9tg3SI4lK17Dc5GO%2BCntawngt0sf4PO51NysE4mqDO9924mqKhHx2ziIs%2BFplPmLKljl1qm2hYRTPxlvrELx6XpA12SPLpuR0AKyxPuziNM88o2aLPQVN5XqziFQgfiOdNW5HZ4&X-Amz-Signature=8bb28b35a45ab0f308b8f2093c151e4543deaf63fa349bfda25c4f643412eb29&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=96081b41780c752f&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBZEUQKY%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T152842Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDhRf8u3il86wjfP44szBbsSVmfoTuoumYuDtwm46ze3wIgBq0XL%2FsBOcj3qVuVlZSq1tgZebPvT8qJ7AI99RNQJ80qjgQIdBAAGgw2Mzc0MjMxODM4MDUiDNB%2Bl6F7ZRKyhUwy%2FyrrA%2FlEfZFHE02Nt9C9w2jxbyZ%2F8QV5gkZ2gRxoI%2FZrB7D4rnWSyItAH8RVYoXvVZAXqFtJyLsqBsMAz%2B1JGX2jEL2%2Fl8cVeQSqPzfq1L2K0eMt5Gmoc6ua1kuI%2BcZFVOxVWRWtAlNwKB2BjXp5zsrEwhS8L%2Fdk6V2L%2F1bwwMBaRwaA5Oaq7prrudpKUHP3GHJFWByBNTK%2BdyW3gKQgBsv%2FEvxy%2BA6xVKyp%2FY9GXZcZpFvSRViC5s2JHQuS7AQoYBUysrUxz3Y17QraOOVDernfHjLlwhZZtlaRs0Q9EBt4JATMg%2FIlGMB3Q%2BK7WXlTxboZg84QIQC%2FwVS9ynKYbyegb%2FMKBgDJXrqdDUk2cIC5BVHgNCpxkZMS%2Ft15AD1DiUKnZh%2FZk%2FAHohQbT3uUVwA2zwdodmrDEy3CfdAvAW0XreDCAcxxZ6OlhOGUyn9W0WFQfWYdsqKGuMu0SiQ1p2JuC0mnU%2F4ECnGe6iJUKr72lJDjy6Ua%2Fs8P%2BJnouBy8aQVxnc3NVQtbXfckIJaEk7R6CjWfiZQktUTSNI9dyjlv4y2YZcGRQGfh4NFywCY3YlD%2BHSK0TvgYxSqkcMz7ibMQvOgIChLUth5r86ht2Wk51z9Gk4zhnBb8tLaidtdYD3R0CQc1uzYx9rwWVgwuMIKZudkGOpYBrK6X6oQ%2FO1SLyzbTFTBloz86IhVSrxT7jPedoascpjO27HUkVOf6hSGcQIkvGFVBBVrL3%2FVurXT6UvaH6TOqRnfF5sAApT%2BPd%2B1w%2BBNp5pW9EBkVq4W%2FlDzP%2BYc7gKTZ35MNqZOLZvCN2pDsiaOebNcF2X6B%2FPWO4rcISnN7WNpeFjiAgYkA1hH3cmmp%2BUEKTYBHu6V6&X-Amz-Signature=6dcb4feccf881324b58097ddc8a3161588048ebe8bb1097dc775caadebee382a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d965351176d94d78&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBZEUQKY%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T152842Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDhRf8u3il86wjfP44szBbsSVmfoTuoumYuDtwm46ze3wIgBq0XL%2FsBOcj3qVuVlZSq1tgZebPvT8qJ7AI99RNQJ80qjgQIdBAAGgw2Mzc0MjMxODM4MDUiDNB%2Bl6F7ZRKyhUwy%2FyrrA%2FlEfZFHE02Nt9C9w2jxbyZ%2F8QV5gkZ2gRxoI%2FZrB7D4rnWSyItAH8RVYoXvVZAXqFtJyLsqBsMAz%2B1JGX2jEL2%2Fl8cVeQSqPzfq1L2K0eMt5Gmoc6ua1kuI%2BcZFVOxVWRWtAlNwKB2BjXp5zsrEwhS8L%2Fdk6V2L%2F1bwwMBaRwaA5Oaq7prrudpKUHP3GHJFWByBNTK%2BdyW3gKQgBsv%2FEvxy%2BA6xVKyp%2FY9GXZcZpFvSRViC5s2JHQuS7AQoYBUysrUxz3Y17QraOOVDernfHjLlwhZZtlaRs0Q9EBt4JATMg%2FIlGMB3Q%2BK7WXlTxboZg84QIQC%2FwVS9ynKYbyegb%2FMKBgDJXrqdDUk2cIC5BVHgNCpxkZMS%2Ft15AD1DiUKnZh%2FZk%2FAHohQbT3uUVwA2zwdodmrDEy3CfdAvAW0XreDCAcxxZ6OlhOGUyn9W0WFQfWYdsqKGuMu0SiQ1p2JuC0mnU%2F4ECnGe6iJUKr72lJDjy6Ua%2Fs8P%2BJnouBy8aQVxnc3NVQtbXfckIJaEk7R6CjWfiZQktUTSNI9dyjlv4y2YZcGRQGfh4NFywCY3YlD%2BHSK0TvgYxSqkcMz7ibMQvOgIChLUth5r86ht2Wk51z9Gk4zhnBb8tLaidtdYD3R0CQc1uzYx9rwWVgwuMIKZudkGOpYBrK6X6oQ%2FO1SLyzbTFTBloz86IhVSrxT7jPedoascpjO27HUkVOf6hSGcQIkvGFVBBVrL3%2FVurXT6UvaH6TOqRnfF5sAApT%2BPd%2B1w%2BBNp5pW9EBkVq4W%2FlDzP%2BYc7gKTZ35MNqZOLZvCN2pDsiaOebNcF2X6B%2FPWO4rcISnN7WNpeFjiAgYkA1hH3cmmp%2BUEKTYBHu6V6&X-Amz-Signature=53f8bbc8a910959d32c6f083f12b16d5c6249087c9607e6d6c1d36fd451cf77d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2aa2599c7e4f89a1&x-notion-source=api)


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
