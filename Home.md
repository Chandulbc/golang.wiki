Welcome to the golang wiki!

package main

import (
	"fmt"
)

func main() {
	nums := []int{9, 2, 4, 1, 0, 6, 8}

	for i, j := range nums {
		_ = j
		x := i

		for k, l := range nums {
			_ = l
			if nums[k] < nums[x] {
				x = k
			}

			nums[i], nums[x] = nums[x], nums[i]

		}
	}
	fmt.Print(nums)
}
