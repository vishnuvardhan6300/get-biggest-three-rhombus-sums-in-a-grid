# get-biggest-three-rhombus-sums-in-a-grid

import java.util.*;

class Solution {
    public int[] getBiggestThree(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        TreeSet<Integer> set = new TreeSet<>();

        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {

                set.add(grid[r][c]);

                for (int k = 1; r-k >= 0 && r+k < m && c-k >= 0 && c+k < n; k++) {

                    int sum = 0;

                    int x = r - k, y = c;

                    for (int d = 0; d < k; d++)
                        sum += grid[x + d][y + d];

                    for (int d = 0; d < k; d++)
                        sum += grid[r + d][c + k - d];

                    for (int d = 0; d < k; d++)
                        sum += grid[r + k - d][c - d];

                    for (int d = 0; d < k; d++)
                        sum += grid[r - d][c - k + d];

                    set.add(sum);
                }
            }
        }

        int size = Math.min(3, set.size());
        int[] res = new int[size];

        for (int i = 0; i < size; i++) {
            res[i] = set.pollLast();
        }

        return res;
    }
}