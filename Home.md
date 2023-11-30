Welcome to the LeetCode wiki!

***

题号 | 题意 | 题解
-- | -- | --
1. 两数之和#哈希表 | 1.题意    1）给定整数数组nums,从nums中找出2不同索引，使其指向值的和为整数target。假定有唯一答案。    2）数组长度范围[2，10^4]，元素范围[-10E9,10E9],target范围[-10E9,10E9].    3）进阶：时间复杂度低于O(n*n)。2.示例    1）输入：nums = [2,7,11,15], target = 9，输出：[0,1]    2）输入：nums = [3,2,4], target = 6，输出：[1,2]    3）输入：nums = [3,3], target = 6，输出：[0,1] | 1.解析：哈希表    1）一次遍历数组，利用map保存<nums[i]，i>键值对，判断是否存在键target - nums[i]。若有则返回索引[map.get(tareget - nums[i]), i].2.代码代码块Javaclass Solution {    public int[] twoSum(int[] nums, int target) {        Map<Integer, Integer> map = new HashMap<>();        int n = nums.length;        for (int i = 0; i < n; i ++) {            if(map.containsKey(nums[i])) {                return new int[] {map.get(nums[i]), i};            }            else {                map.put(target - nums[i], i);            }        }        return new int[] {-1, -1};    }}3.复杂度    1）时：O(n)    2）空：O(n)
2. 两数相加#链表 | 1.题意    1）给定2非空单链表，表示2非负整数，每位数字按照逆序方式排列。计算2链表加和，以链表形式返回。    2）链表均不含前导零。节点个数范围[1,100]，节点值范围[0,9]。2.示例    1）输入：l1 = [2,4,3], l2 = [5,6,4]，输出：[7,0,8]    2）输入：l1 = [0], l2 = [0]，输出：[0]    3）输入：l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]，输出：[8,9,9,9,0,0,0,1].     --> | 1.解析：遍历链表    1）同步遍历2单链表，计算加和并创建新节点插入结果链表尾部。计算结束不要忽略是否新增一节点。2.代码代码块Java/** * Definition for singly-linked list. * public class ListNode { *     int val; *     ListNode next; *     ListNode() {} *     ListNode(int val) { this.val = val; } *     ListNode(int val, ListNode next) { this.val = val; this.next = next; } * } */class Solution {    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {        ListNode cur1 = l1, cur2 = l2;        int rest = 0;        ListNode dummyHead = new ListNode(-1);        ListNode pre = dummyHead;        while (cur1 != null \|\| cur2 != null) {            int x = (cur1 == null ? 0 : cur1.val);            int y = (cur2 == null ? 0 : cur2.val);            int sum = x + y + rest;            ListNode node = new ListNode(sum % 10);            rest = sum / 10;            pre.next = node;            pre = node;            if (cur1 != null) {                cur1 = cur1.next;            };            if (cur2 != null) {                cur2 = cur2.next;            }        }        if (rest != 0) {            pre.next = new ListNode(rest);        }        return dummyHead.next;    }}3.复杂度    1）时：O(max(m,n))-m、n为2链表长度。    2）空：O(1)
3. 无重复字符的最长子串#双指针-滑动窗口#动态规划 | 1.题意    1）给定字符串s，找出不含重复字符的最长子串长度。    2）s长度[0，5*10E4]，元素由英文字母、数字、符号、空格组成。2.示例    1）输入: s = "abcabcbb"，输出: 3     2）输入: s = "bbbbb"，输出: 1    3）输入: s = "pwwkew"，输出: 3    4）输入: s = ""，输出: 0。 | 1.解析：双指针-滑动窗口    1）left、right指针构成一个滑动窗口。分别表示当前子串起、始索引。    2）left右移时，right静止或右移。因为[left，rigth]内无重复字符，则[left+1，right]必定也无重复字符    3）left逐渐由最左侧向最右侧遍历，right同步迁移。更新遍历过程中，子串长度最大值，返回即可。2.代码代码块Javaclass Solution {    public int lengthOfLongestSubstring(String s) {        int n = s.length();        int left = 0;        int right = 0;        int maxLen = 0;        int[] indexs = new int[128];        Arrays.fill(indexs, -1);​        while (left <= right && right < n) {            char c = s.charAt(right);            if (indexs[c] < left) {                maxLen = Math.max(maxLen, right - left + 1);                              indexs[c] = right;                right ++;                            }            else {                left = indexs[c] + 1;            }                }        return maxLen;    }}3.复杂度    1）时：O(n)    2）空：O(\|∑\|)-字符集大小，ASCII集合大小128.1.解析：动态规划（自己面试所想，当晚发现竟然运行成功）    1）int[n] dp。dp[i]表示以索引i结尾，无重复字串长度。    2）int[128] index表示当前索引i处元素c，之前出现的索引位置。初始赋值：Arrays.fill(index, -1);    3）int startIndex = i -dp[i - 1]代表i-1处结尾、字串起始位置，int j = index[c]当前元素c之前出现位置。状态转移方程：            1.startIndex >  j时，dp[i] = dp[i - 1] + 1;            2.startIndex ≤ j时，dp[i] = i - j;    4）初始条件：dp[0] = 1，index[0] = 0, maxLength = 1。遍历字符串后，更新maxLength，结束后返回。    5）空间优化：dp[i]仅和dp[i - 1]有关，用一个变量代替。2.代码代码块Javaclass Solution {    public int lengthOfLongestSubstring(String s) {        int n = s.length();        int[] dp = new int[n + 1];        int maxLen = 0;        Map<Character, Integer> map = new HashMap<>();        for (int i = 1; i <= n; i ++) {            char c = s.charAt(i - 1);            int preIndex = map.getOrDefault(c, -1);            int startIndex = i - 1 - dp[i - 1];            //判断是否出现过            if (preIndex < startIndex) {//未出现                dp[i] = dp[i - 1] + 1;            }            else {                dp[i] = i - 1 - preIndex;            }            map.put(c, i - 1);            maxLen = Math.max(maxLen, dp[i]);                    }        return maxLen;    }}​代码块Javaclass Solution {    public int lengthOfLongestSubstring(String s) {        int n = s.length();        int[] indexs = new int[128];        Arrays.fill(indexs, -1);        int curLen = 0;        int maxLen = 0;                for (int i = 1; i <= n; i ++) {            char c = s.charAt(i - 1);            int preIndex = indexs[c];            int startIndex = i - 1 - curLen;            if (preIndex < startIndex) {                curLen ++;            }            else {                curLen = i - 1 - preIndex;            }​            indexs[c] = i - 1;            maxLen = Math.max(maxLen, curLen);        }        return maxLen;    }}3.复杂度    1）时：O(n)    2）空：O(n + \|∑\|) -> O(\|∑\|)         -\|∑\|为字符集大小128
4. 寻找两个正序数组的中位数#二分 | 1.题意    1）给定2正序数组nums1、nums2，找出2数组中位数，时间复杂度O(log(m+n))。    2）2数组长度m、n范围[0,1000]，m+n[1,2000]，数组元素[-10E6,10E6]。2.示例    1）输入：nums1 = [1,3], nums2 = [2]，输出：2.00000    2）输入：nums1 = [1,2], nums2 = [3,4]，输出：2.50000    3）输入：nums1 = [0,0], nums2 = [0,0]，输出：0.00000    4）输入：nums1 = [], nums2 = [1]，输出：1.00000    5）输入：nums1 = [2], nums2 = []，输出：2.00000. | 1.解析：二分查找    1）将查找中位数问题转换为：找出2有序数组中第k个大的数。    2）比较2数组中第k1个数、k2个数大小。其中k1+ k2=k。            1. nums1[index1 +k1 - 1] < nums2[index2 + k2 - 1],说明nums1中[index1、index1 + 1...index1 + k1 -1]元素排在较低位，第k大的数不可能出现在该序列，舍弃；            2.nums1[index1 + k1 - 1] > nums2[index2 + k2 - 1]，同理，舍弃nums2中[index2、index2+1...index2 + k2 - 1]序列；            3.nums1[index1 + k1 -1] = nums2[index2 + k2 - 1]，此时第k大数为2者之一，且2者相同，返回其中之一即可。    3）为使得效率高，需仅可能平分，即k1 = k2 = k/2。考虑到边界条件，赋值为：k1 = Math.min(k/2， len1)，k2 = k - k1。2.代码代码块Javaclass Solution {    public double findMedianSortedArrays(int[] nums1, int[] nums2) {        int m = nums1.length;        int n = nums2.length;        int k1 = (m + n) / 2;        int k2 = k1 + 1;        if ((m + n) % 2 == 0) {            double num1 = findKth(nums1, m, nums2, n, k1);            double num2 = findKth(nums1, m, nums2, n, k2);            return (num1 + num2) / 2.0;        }        else {            return findKth(nums1, m, nums2, n, k2);        }    }​    private double findKth(int[] nums1, int len1, int[] nums2, int len2, int k) {        if (len1 > len2) {            return findKth(nums2, len2, nums1, len1, k);        }        if (len1 == 0) {            return nums2[nums2.length - len2 + k - 1];        }        if (k == 1) {            return Math.min(nums1[nums1.length - len1], nums2[nums2.length - len2]);        }        int k1 = Math.min(k / 2, len1);        int k2 = k - k1;        int index1 = nums1.length - len1 + k1 - 1;        int index2 = nums2.length - len2 + k2 - 1;        if (nums1[index1] == nums2[index2]) {            return nums1[index1];        }        if (nums1[index1] < nums2[index2]) {            return findKth(nums1,len1 - k1, nums2, len2, k2);        }        else {            return findKth(nums1, len1, nums2, len2 - k2, k1);        }    }}3.复杂度    1）时：O(log(m+n))    2）空：O(1)-虽然为递归，但是为尾递归。
5. 最长回文子串#中心扩展法#马拉车算法 | 1.题意    1）给定字符串s，仅由数字和英文字母组成    2）1 <= s.length <= 1000.2.要求    1）找出s中最长回文子串。3.示例    1）输入：s = "babad"        输出："bab"    2）输入：s = "cbbd"         输出："bb"    3）输入：s = "a"         输出："a"    4）输入：s = "ac"         输出："a" | 解法一：中心扩展法1.解析    1）遍历字符串s,分别以(i, i), (i, i+1)为中心，向两侧拓展，判断回文边界；    2）保留最长回文长度的（left，right）索引，得到回文子串.2.代码代码块Java​class Solution {    public String longestPalindrome(String s) {        if (s == null \|\| s.length() == 0) {            return "";        }        int maxLen = 0;        int left = 0;        int right = 0;        for (int i = 0; i < s.length(); i ++) {            int len1 = getLength(s, i, i);            int len2 = getLength(s, i, i + 1);            int len = Math.max(len1, len2);            if (len > maxLen) {                maxLen = len;                right = i + (len >> 1);                left = right - len + 1;             }        }        return s.substring(left, right + 1);    }        private int getLength(String s, int left, int right) {        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {            left --;            right ++;        }         return right - left - 1;    }    }​​3.复杂度    1）时：O(n*n)    2）空：O(1)解法二：Manacher-马拉车算法1.解析    1）在中心扩展法基础上优化而来。将s转化为char[] array, 以int[] len代表各字母臂长；    2）在一次遍历array至索引i中, [left,i_mirror,center,i, right]，尽可能将len[i]初值变大，减少计算量，变化为Math.min(len[i_mirror], right - i)；然后利用中心拓展法将len[i] ++;    3）保存len[i]最大时的起止索引[l,r]。返回s.substring(l, r).    4）经计算：len[index]恰好是原字符串子串回文长度，原回文子串起始索引i、对应array回文子串起始索引有：2 * (i + 1) + 1 - 1 = j + 1 = s.charAt(i)字母在构造数组中的个数（从1开始数），即 i = (j - 1) / 2.2.代码代码块Javaclass Solution {    public String longestPalindrome(String s) {        char[] array = translate(s);        int n = array.length;        int[] len = new int[n];​        int center = 1;//        int right = 1;//        int middleIndex = -1;//        int maxLen = -1;//​        for (int i = 1; i < n - 1; i ++) {            int mirror_i = 2 * center - i;            if (right > i) {                len[i] = Math.min(right - i, len[mirror_i]);            }            while (array[i + len[i] + 1] == array[i - len[i] - 1]) {                len[i] ++;            }            if (i + len[i] > right) {                right = i + len[i];                center = i;            }            if (len[i] > maxLen) {                maxLen = len[i];                middleIndex = i;            }        }        int start = (middleIndex - maxLen - 1) / 2;        int end = start + maxLen;        return s.substring(start, end);     }​    private char[] translate(String s) {        int n = s.length();        char[] array = new char[2 * n + 3];        int index = 0;        array[index ++] = '^';        array[index ++] = '#';        for (int i = 0; i < n; i ++) {            array[index ++] = s.charAt(i);            array[index ++] = '#';        }         array[index] = '$';        return array;    }​}3.复杂度    1）时：O(n)    2）空：O(n)
7. 整数反转#数字 | 1.题意    1）给定1个32位有符号整数x，将x数字翻转返回，若超出整数表达范围返回0。中间不能使用62位整数。    2）x范围[-2^31，2^31-1].2.示例    1）输入：x = 123，输出：321    2）输入：x = -123，输出：-321    3）输入：x = 120，输出：21    4）输入：x = 0，输出：0. | 1.解析:数字    1）逐步获得x个位数字digit，并将digit追加到结果res中。[x = x / 10; res = res * 10 + digit]    2）边界条件：需关注res计算过程中是否超出表达范围。                       1. (res > Integer.MAX_VALUE / 10) \|\| (res == Integer.MAX_VALUE / 10 && digit > Integer.MAX_VALUE % 10);                       2.(res < Integer.MIN_VALUE / 10) \|\| (res == Integer.MIN_VALUE / 10 && digit < Integer.MIN_VALUE % 10);    3）优化。            1.Integer.MAX_VALUE = 2147483647，当res =  MAX / 10时，digit取值范围为1、或2，MAX / 10 = 7，则此时(res == MAX / 10 && digit > MAX % 7)不可能成立，判断溢出条件简化为(res > MAX / 10)。            2.判断溢出最小值，条件简化同理。2.代码代码块Javaclass Solution {    public int reverse(int x) {        int res = 0;        while (x != 0) {            int digit = x % 10;            if (res > Integer.MAX_VALUE / 10 \|\| (res == Integer.MAX_VALUE / 10 && digit > Integer.MAX_VALUE % 10)) {                return 0;            }            if (res < Integer.MIN_VALUE / 10 \|\| (res == Integer.MIN_VALUE / 10 && digit < Integer.MIN_VALUE % 10)) {                return 0;            }            res = res * 10 + digit;            x /= 10;        }        return res;    }}代码块Javaclass Solution {    public int reverse(int x) {             int res = 0;        while (x != 0) {            if (res > Integer.MAX_VALUE / 10 \|\| res < Integer.MIN_VALUE / 10) {                return 0;            }            res = res * 10 + x % 10;            x /= 10;​        }        return res;            }}3.复杂度    1）时：O(logN)-数字位数    2）空：O(1)
8. 字符串转换整数 (atoi)#字符串#数学 | 1.题意    1）将字符串s转换为32位整数。丢弃无用前导空格，判断首元素为'+'、'-'，没有则默认为正数。遇到非数字字符则读取结束。默认返回0。数值溢出注意截断。    2）s长度范围[0，200]，元素为英文字母(大小写)、数字(0-9)、' '、'+'、'-'、'.'构成。2.示例    1）输入：s = "42"，输出：42    2）输入：s = "   -42"，输出：-42    3）输入：s = "4193 with words"，输出：4193    4）输入：s = "words and 987"，输出：0    5）输入：s = "-91283472332"，输出：-2147483648。 | 1.解析：遍历    1）遍历字符串，丢弃前导空格，并注意判断前导符号'+'、'-'。    2）遇到数字累计计算即可，注意判断是否溢出。计算结束后注意返回正负。    3）①初始版。正数、负数因取值绝对值范围不同，分开判断；②正数、负数统一起来判断。2.代码代码块Javaclass Solution {    public int myAtoi(String s) {        char[] array = s.toCharArray();        int n = array.length;        int res = 0;        int index = 0;        while (index < n && array[index] == ' ') {            index ++;        }        int sign = 1;        if (index < n) {            if (array[index] == '-') {                sign = -1;                index ++;            }            else if (array[index] == '+') {                sign = 1;                index ++;            }        }​        while (index < n && isValid(array[index])) {            int digit = array[index] - '0';            if (res > Integer.MAX_VALUE / 10 \|\| (res == Integer.MAX_VALUE / 10 && digit > Integer.MAX_VALUE % 10)) {                return sign == 1 ? Integer.MAX_VALUE : Integer.MIN_VALUE;            }            res = res * 10 + digit;            index ++;        }        return sign * res;    }​    private boolean isValid(char c) {        return c >= '0' && c <= '9';         }}3.复杂度    1）时：O(n)    2）空：O(1)
9. 回文数#数字 | 1.题意    1）判定整数x是否是回文数（从左向右读和从右向左读一样）。    2）x范围[-2^31,2^31-1]。进阶：不可将其转换为字符串。2.示例    1）输入：x = 121，输出：true    2）输入：x = -121，输出：false    3）输入：x = 10，输出：false    4）输入：x = -101，输出：false. | 1.解析：数学-翻转一半数字    1）执行循环：将x右侧位数逐一抹除，reverse的Num逐渐将抹除位添加在右侧。直到x<=reversedNumt=退出循环。    2）最后判断：x==reversedNum \|\| x == reversedNum / 10.2.代码代码块Javaclass Solution {    public boolean isPalindrome(int x) {        if (x == 0) {            return true;        }        if (x < 0) {            return false;        }        if (x % 10 == 0) {            return false;        }        int a = x, b = 0;        while (a > b) {            int digit = a % 10;            a /= 10;            b = b * 10 + digit;        }        return a == b \|\| a == b / 10;    }}3.复杂度    1）时：O(logN)    2）空：O(1)
10. 正则表达式匹配#字符串#动态规划 | 1.题意    1）给定字符串s与模板p是否匹配。'.'元素匹配任意字符，'*'匹配0~n个前邻字符、且保证出现时前面可匹配到有效字符。    2）s长度[1, 20]，p长度[1, 30]，s元素['a'~'z']，p元素['a'~'z'、'.'、'*']。2.示例    1）输入：s = "aa", p = "a"，输出：false    2）输入：s = "aa", p = "a*"，输出：true    3）输入：s = "ab", p = ".*"，输出：true。 | 1.1 解析：动态规划-递归    1）建立boolean[m+1][n+1] dp。dp[i][j]表示「s中前i个元素、p中前j个元素」是否匹配。状态转移方程:              ①p[j - 1] == '*'时。若『s[i - 1]、p[j - 2]』元素匹配，dp[i][j] = dp[i - 1][j] \|\| dp[i][j - 2]；                                         否则dp[i][j] = dp[i][j - 2]              ②p[j - 1] != '*'时。若『s[i - 1]、p[j - 1]』元素匹配，dp[i][j] = dp[i - 1][j - 1]；                                         否则为false。    2）元素匹配包含两种情况：「s[i] == p[j] \|\| p[j] == '.'」。    3）边界条件：dp[0][0] = true。另外因为p中可能出现'*'元素，dp[0][j]也可能为true。2.代码代码块Javaclass Solution {    //273→286    public boolean isMatch(String s, String p) {        int m = s.length();        int n = p.length();        boolean[][] dp = new boolean[m + 1][n + 1];        dp[0][0] = true;                for (int i = 0; i <= m; ++i) {         //答案​            for (int j = 1; j <= n; j ++) {                if (p.charAt(j - 1) == '*') {                    if (match(s, p, i - 1, j - 2)) {                        dp[i][j] = dp[i - 1][j] \|\| dp[i][j - 2];                    }                    else {                        dp[i][j] = dp[i][j - 2];                    }                }                else {                    if (match(s, p, i - 1, j - 1)) {                        dp[i][j] = dp[i - 1][j - 1];                    }​                    else {                        dp[i][j] = false;                    }                }            }        }        return dp[m][n];    }​    private boolean match(String s, String p, int i, int j) {​        if (i < 0) {        //答案            return false;       //答案        }                   //答案​        if (s.charAt(i) == p.charAt(j) \|\| p.charAt(j) == '.') {            return true;        }        else {            return false;        }    }​}​代码块Javaclass Solution {    public boolean isMatch(String s, String p) {        int m = s.length();        int n = p.length();        boolean[][] dp = new boolean[m + 1][n + 1];        dp[0][0] = true;​        for (int i = 0; i <= m; ++i) {            for (int j = 1; j <= n; j ++) {                if (p.charAt(j - 1) == '*') {                    if (match(s, p, i - 1, j - 2)) {                        dp[i][j] = dp[i - 1][j] \|\| dp[i][j - 2];                    }                    else {                        dp[i][j] = dp[i][j - 2];                    }                }                else if (match(s, p, i - 1, j - 1)) {                    dp[i][j] = dp[i - 1][j - 1];                }            }        }        return dp[m][n];    }​    private boolean match(String s, String p, int i, int j) {        if (i < 0) {            return false;         }        return (s.charAt(i) == p.charAt(j) \|\| p.charAt(j) == '.');     }}​3.复杂度    1）时：O(m * n)    2）空：O(m * n)1.2 解析：动态规划-迭代    ①boolean[m+1][n+1] dp。dp[i][j]代表s中前i个字符、p中前j个字符是否匹配。    ②边界条件：I. dp[0][0] = true;                      II. 若对2、4、6...j等偶数，p(j-1)均为"*"，则dp[0][j] = true;    ③状态转移方程：          I.  若s(i-1) == p(j-1) \|\| p(j-1) == '.'时，dp[i][j] = dp[i-1][j-1];          II. 若p(j-1) == '*'时：                1.若s(i-1) ≠ p(j-2)，dp[i][j] = dp[i][j-2]                2.若s(i-1) ＝ p(j-2)，dp[i][j] = dp[i][j-2] \|\| dp[i-1][j]2.代码代码块Javaclass Solution {    public boolean isMatch(String s, String p) {        int m = s.length();        int n = p.length();        boolean[][] dp = new boolean[m + 1][n + 1];        dp[0][0] = true;​        for (int j = 2; j <= n && p.charAt(j - 1) == '*'; j += 2) {            dp[0][j] = true;        }​        for (int i = 1; i <= m; i ++) {            char c1 = s.charAt(i - 1);            for (int j = 1; j <= n; j ++) {                char c2 = p.charAt(j - 1);                if (c2 == '.' \|\| c2 == c1) {                    dp[i][j] = dp[i - 1][j - 1];                }                else if (c2 == '*') {                    dp[i][j] = dp[i][j - 2];                    char c3 = p.charAt(j - 2);                    if (c3 == '.' \|\| c3 == c1) {                        dp[i][j] \|= dp[i - 1][j];                    }                }            }        }        return dp[m][n];    }}​3.复杂度    ①时：O(m * n)    ②空：O(m * n)
  | 1.题意    ①    ②    ③2.示例    ①    ②    ③ | 1.解析：    ①    ②    ③2.代码代码块Java​​​​3.复杂度    ①时：O()    ②空：O()

<span class="placeholder-for-copy" style="box-sizing: border-box; font-family: __SYMBOL, citadelSpecialFont, system-ui, -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, SimSun, sans-serif; font-variant-ligatures: none; font-variant-numeric: tabular-nums; -webkit-tap-highlight-color: rgba(0, 0, 0, 0); position: fixed; top: -10000px; color: rgb(51, 51, 51); font-size: 14px; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: pre-wrap; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"> </span>题号

题意

题解

[1. 两数之和](https://leetcode-cn.com/problems/two-sum)

#哈希表

1.题意

    1）给定整数数组nums,从nums中找出2不同索引，使其指向值的和为整数target。假定有唯一答案。

    2）数组长度范围[2，10^4]，元素范围[-10E9,10E9],target范围[-10E9,10E9].

    3）进阶：时间复杂度低于O(n*n)。

2.示例

    1）输入：nums = [2,7,11,15], target = 9，输出：[0,1]

    2）输入：nums = [3,2,4], target = 6，输出：[1,2]

    3）输入：nums = [3,3], target = 6，输出：[0,1]

1.解析：哈希表

    1）一次遍历数组，利用map保存<nums[i]，i>键值对，判断是否存在键target - nums[i]。若有则返回索引[map.get(tareget - nums[i]), i].

2.代码

代码块
Java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> map = new HashMap<>();
        int n = nums.length;
        for (int i = 0; i < n; i ++) {
            if(map.containsKey(nums[i])) {
                return new int[] {map.get(nums[i]), i};
            }
            else {
                map.put(target - nums[i], i);
            }
        }
        return new int[] {-1, -1};
    }
}
3.复杂度

    1）时：O(n)

    2）空：O(n)

[2. 两数相加](https://leetcode-cn.com/problems/add-two-numbers/)

#链表

1.题意

    1）给定2非空单链表，表示2非负整数，每位数字按照逆序方式排列。计算2链表加和，以链表形式返回。

    2）链表均不含前导零。节点个数范围[1,100]，节点值范围[0,9]。

2.示例

    1）输入：l1 = [2,4,3], l2 = [5,6,4]，输出：[7,0,8]

    2）输入：l1 = [0], l2 = [0]，输出：[0]

    3）输入：l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]，输出：[8,9,9,9,0,0,0,1].

     --> 

1.解析：遍历链表

    1）同步遍历2单链表，计算加和并创建新节点插入结果链表尾部。计算结束不要忽略是否新增一节点。

2.代码

代码块
Java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode cur1 = l1, cur2 = l2;
        int rest = 0;
        ListNode dummyHead = new ListNode(-1);
        ListNode pre = dummyHead;
        while (cur1 != null || cur2 != null) {
            int x = (cur1 == null ? 0 : cur1.val);
            int y = (cur2 == null ? 0 : cur2.val);
            int sum = x + y + rest;
            ListNode node = new ListNode(sum % 10);
            rest = sum / 10;
            pre.next = node;
            pre = node;
            if (cur1 != null) {
                cur1 = cur1.next;
            };
            if (cur2 != null) {
                cur2 = cur2.next;
            }
        }
        if (rest != 0) {
            pre.next = new ListNode(rest);
        }
        return dummyHead.next;
    }
}
3.复杂度

    1）时：O(max(m,n))-m、n为2链表长度。

    2）空：O(1)

[3. 无重复字符的最长子串](https://leetcode-cn.com/problems/longest-substring-without-repeating-characters/)

#双指针-滑动窗口

#动态规划

1.题意

    1）给定字符串s，找出不含重复字符的最长子串长度。

    2）s长度[0，5*10E4]，元素由英文字母、数字、符号、空格组成。

2.示例

    1）输入: s = "abcabcbb"，输出: 3 

    2）输入: s = "bbbbb"，输出: 1

    3）输入: s = "pwwkew"，输出: 3

    4）输入: s = ""，输出: 0。

1.解析：双指针-滑动窗口

    1）left、right指针构成一个滑动窗口。分别表示当前子串起、始索引。

    2）left右移时，right静止或右移。因为[left，rigth]内无重复字符，则[left+1，right]必定也无重复字符

    3）left逐渐由最左侧向最右侧遍历，right同步迁移。更新遍历过程中，子串长度最大值，返回即可。

2.代码

代码块
Java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int n = s.length();
        int left = 0;
        int right = 0;
        int maxLen = 0;
        int[] indexs = new int[128];
        Arrays.fill(indexs, -1);
​
        while (left <= right && right < n) {
            char c = s.charAt(right);
            if (indexs[c] < left) {
                maxLen = Math.max(maxLen, right - left + 1);              
                indexs[c] = right;
                right ++;                
            }
            else {
                left = indexs[c] + 1;
            }
        
        }
        return maxLen;
    }
}
3.复杂度

    1）时：O(n)

    2）空：O(|∑|)-字符集大小，ASCII集合大小128.

1.解析：动态规划（自己面试所想，当晚发现竟然运行成功）

    1）int[n] dp。dp[i]表示以索引i结尾，无重复字串长度。

    2）int[128] index表示当前索引i处元素c，之前出现的索引位置。初始赋值：Arrays.fill(index, -1);

    3）int startIndex = i -dp[i - 1]代表i-1处结尾、字串起始位置，int j = index[c]当前元素c之前出现位置。状态转移方程：

            1.startIndex >  j时，dp[i] = dp[i - 1] + 1;

            2.startIndex ≤ j时，dp[i] = i - j;

    4）初始条件：dp[0] = 1，index[0] = 0, maxLength = 1。遍历字符串后，更新maxLength，结束后返回。

    5）空间优化：dp[i]仅和dp[i - 1]有关，用一个变量代替。

2.代码

代码块
Java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int n = s.length();
        int[] dp = new int[n + 1];
        int maxLen = 0;
        Map<Character, Integer> map = new HashMap<>();
        for (int i = 1; i <= n; i ++) {
            char c = s.charAt(i - 1);
            int preIndex = map.getOrDefault(c, -1);
            int startIndex = i - 1 - dp[i - 1];
            //判断是否出现过
            if (preIndex < startIndex) {//未出现
                dp[i] = dp[i - 1] + 1;
            }
            else {
                dp[i] = i - 1 - preIndex;
            }
            map.put(c, i - 1);
            maxLen = Math.max(maxLen, dp[i]);
            
        }
        return maxLen;
    }
}
​
代码块
Java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int n = s.length();
        int[] indexs = new int[128];
        Arrays.fill(indexs, -1);
        int curLen = 0;
        int maxLen = 0;
        
        for (int i = 1; i <= n; i ++) {
            char c = s.charAt(i - 1);
            int preIndex = indexs[c];
            int startIndex = i - 1 - curLen;
            if (preIndex < startIndex) {
                curLen ++;
            }
            else {
                curLen = i - 1 - preIndex;
            }
​
            indexs[c] = i - 1;
            maxLen = Math.max(maxLen, curLen);
        }
        return maxLen;
    }
}
3.复杂度

    1）时：O(n)

    2）空：O(n + |∑|) -> O(|∑|)         -|∑|为字符集大小128

[4. 寻找两个正序数组的中位数](https://leetcode-cn.com/problems/median-of-two-sorted-arrays/)

#二分

1.题意

    1）给定2正序数组nums1、nums2，找出2数组中位数，时间复杂度O(log(m+n))。

    2）2数组长度m、n范围[0,1000]，m+n[1,2000]，数组元素[-10E6,10E6]。

2.示例

    1）输入：nums1 = [1,3], nums2 = [2]，输出：2.00000

    2）输入：nums1 = [1,2], nums2 = [3,4]，输出：2.50000

    3）输入：nums1 = [0,0], nums2 = [0,0]，输出：0.00000

    4）输入：nums1 = [], nums2 = [1]，输出：1.00000

    5）输入：nums1 = [2], nums2 = []，输出：2.00000.

1.解析：二分查找

    1）将查找中位数问题转换为：找出2有序数组中第k个大的数。

    2）比较2数组中第k1个数、k2个数大小。其中k1+ k2=k。

            1. nums1[index1 +k1 - 1] < nums2[index2 + k2 - 1],说明nums1中[index1、index1 + 1...index1 + k1 -1]元素排在较低位，第k大的数不可能出现在该序列，舍弃；

            2.nums1[index1 + k1 - 1] > nums2[index2 + k2 - 1]，同理，舍弃nums2中[index2、index2+1...index2 + k2 - 1]序列；

            3.nums1[index1 + k1 -1] = nums2[index2 + k2 - 1]，此时第k大数为2者之一，且2者相同，返回其中之一即可。

    3）为使得效率高，需仅可能平分，即k1 = k2 = k/2。考虑到边界条件，赋值为：k1 = Math.min(k/2， len1)，k2 = k - k1。

2.代码

代码块
Java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        int m = nums1.length;
        int n = nums2.length;
        int k1 = (m + n) / 2;
        int k2 = k1 + 1;
        if ((m + n) % 2 == 0) {
            double num1 = findKth(nums1, m, nums2, n, k1);
            double num2 = findKth(nums1, m, nums2, n, k2);
            return (num1 + num2) / 2.0;
        }
        else {
            return findKth(nums1, m, nums2, n, k2);
        }
    }
​
    private double findKth(int[] nums1, int len1, int[] nums2, int len2, int k) {
        if (len1 > len2) {
            return findKth(nums2, len2, nums1, len1, k);
        }
        if (len1 == 0) {
            return nums2[nums2.length - len2 + k - 1];
        }
        if (k == 1) {
            return Math.min(nums1[nums1.length - len1], nums2[nums2.length - len2]);
        }
        int k1 = Math.min(k / 2, len1);
        int k2 = k - k1;
        int index1 = nums1.length - len1 + k1 - 1;
        int index2 = nums2.length - len2 + k2 - 1;
        if (nums1[index1] == nums2[index2]) {
            return nums1[index1];
        }
        if (nums1[index1] < nums2[index2]) {
            return findKth(nums1,len1 - k1, nums2, len2, k2);
        }
        else {
            return findKth(nums1, len1, nums2, len2 - k2, k1);
        }
    }
}
3.复杂度

    1）时：O(log(m+n))

    2）空：O(1)-虽然为递归，但是为尾递归。

[5. 最长回文子串](https://leetcode-cn.com/problems/longest-palindromic-substring)

#中心扩展法

#马拉车算法

1.题意

    1）给定字符串s，仅由数字和英文字母组成

    2）1 <= s.length <= 1000.

2.要求

    1）找出s中最长回文子串。

3.示例

    1）输入：s = "babad"

        输出："bab"

    2）输入：s = "cbbd"

         输出："bb"

    3）输入：s = "a"

         输出："a"

    4）输入：s = "ac"

         输出："a"

解法一：中心扩展法

1.解析

    1）遍历字符串s,分别以(i, i), (i, i+1)为中心，向两侧拓展，判断回文边界；

    2）保留最长回文长度的（left，right）索引，得到回文子串.

2.代码

代码块
Java
​
class Solution {
    public String longestPalindrome(String s) {
        if (s == null || s.length() == 0) {
            return "";
        }
        int maxLen = 0;
        int left = 0;
        int right = 0;
        for (int i = 0; i < s.length(); i ++) {
            int len1 = getLength(s, i, i);
            int len2 = getLength(s, i, i + 1);
            int len = Math.max(len1, len2);
            if (len > maxLen) {
                maxLen = len;
                right = i + (len >> 1);
                left = right - len + 1; 
            }
        }
        return s.substring(left, right + 1);
    }
    
    private int getLength(String s, int left, int right) {
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            left --;
            right ++;
        } 
        return right - left - 1;
    }
    
}
​
​
3.复杂度

    1）时：O(n*n)

    2）空：O(1)

解法二：Manacher-马拉车算法

1.解析

    1）在中心扩展法基础上优化而来。将s转化为char[] array, 以int[] len代表各字母臂长；

    2）在一次遍历array至索引i中, [left,i_mirror,center,i, right]，尽可能将len[i]初值变大，减少计算量，变化为Math.min(len[i_mirror], right - i)；然后利用中心拓展法将len[i] ++;

    3）保存len[i]最大时的起止索引[l,r]。返回s.substring(l, r).

    4）经计算：len[index]恰好是原字符串子串回文长度，原回文子串起始索引i、对应array回文子串起始索引有：2 * (i + 1) + 1 - 1 = j + 1 = s.charAt(i)字母在构造数组中的个数（从1开始数），即 i = (j - 1) / 2.

2.代码

代码块
Java
class Solution {
    public String longestPalindrome(String s) {
        char[] array = translate(s);
        int n = array.length;
        int[] len = new int[n];
​
        int center = 1;//
        int right = 1;//
        int middleIndex = -1;//
        int maxLen = -1;//
​
        for (int i = 1; i < n - 1; i ++) {
            int mirror_i = 2 * center - i;
            if (right > i) {
                len[i] = Math.min(right - i, len[mirror_i]);
            }
            while (array[i + len[i] + 1] == array[i - len[i] - 1]) {
                len[i] ++;
            }
            if (i + len[i] > right) {
                right = i + len[i];
                center = i;
            }
            if (len[i] > maxLen) {
                maxLen = len[i];
                middleIndex = i;
            }
        }
        int start = (middleIndex - maxLen - 1) / 2;
        int end = start + maxLen;
        return s.substring(start, end);
     }
​
    private char[] translate(String s) {
        int n = s.length();
        char[] array = new char[2 * n + 3];
        int index = 0;
        array[index ++] = '^';
        array[index ++] = '#';
        for (int i = 0; i < n; i ++) {
            array[index ++] = s.charAt(i);
            array[index ++] = '#';
        } 
        array[index] = '$';
        return array;
    }
​
}
3.复杂度

    1）时：O(n)

    2）空：O(n)

[7. 整数反转](https://leetcode-cn.com/problems/reverse-integer/)

#数字

1.题意

    1）给定1个32位有符号整数x，将x数字翻转返回，若超出整数表达范围返回0。中间不能使用62位整数。

    2）x范围[-2^31，2^31-1].

2.示例

    1）输入：x = 123，输出：321

    2）输入：x = -123，输出：-321

    3）输入：x = 120，输出：21

    4）输入：x = 0，输出：0.

1.解析:数字

    1）逐步获得x个位数字digit，并将digit追加到结果res中。[x = x / 10; res = res * 10 + digit]

    2）边界条件：需关注res计算过程中是否超出表达范围。

                       1. (res > Integer.MAX_VALUE / 10) || (res == Integer.MAX_VALUE / 10 && digit > Integer.MAX_VALUE % 10);

                       2.(res < Integer.MIN_VALUE / 10) || (res == Integer.MIN_VALUE / 10 && digit < Integer.MIN_VALUE % 10);

    3）优化。

            1.Integer.MAX_VALUE = 2147483647，当res =  MAX / 10时，digit取值范围为1、或2，MAX / 10 = 7，则此时(res == MAX / 10 && digit > MAX % 7)不可能成立，判断溢出条件简化为(res > MAX / 10)。

            2.判断溢出最小值，条件简化同理。

2.代码

代码块
Java
class Solution {
    public int reverse(int x) {
        int res = 0;
        while (x != 0) {
            int digit = x % 10;
            if (res > Integer.MAX_VALUE / 10 || (res == Integer.MAX_VALUE / 10 && digit > Integer.MAX_VALUE % 10)) {
                return 0;
            }
            if (res < Integer.MIN_VALUE / 10 || (res == Integer.MIN_VALUE / 10 && digit < Integer.MIN_VALUE % 10)) {
                return 0;
            }
            res = res * 10 + digit;
            x /= 10;
        }
        return res;
    }
}
代码块
Java
class Solution {
    public int reverse(int x) {     
        int res = 0;
        while (x != 0) {
            if (res > Integer.MAX_VALUE / 10 || res < Integer.MIN_VALUE / 10) {
                return 0;
            }
            res = res * 10 + x % 10;
            x /= 10;
​
        }
        return res;        
    }
}
3.复杂度

    1）时：O(logN)-数字位数

    2）空：O(1)

[8. 字符串转换整数 (atoi)](https://leetcode-cn.com/problems/string-to-integer-atoi/)

#字符串

#数学

1.题意

    1）将字符串s转换为32位整数。丢弃无用前导空格，判断首元素为'+'、'-'，没有则默认为正数。遇到非数字字符则读取结束。默认返回0。数值溢出注意截断。

    2）s长度范围[0，200]，元素为英文字母(大小写)、数字(0-9)、

' '、'+'、'-'、'.'构成。

2.示例

    1）输入：s = "42"，输出：42

    2）输入：s = "   -42"，输出：-42

    3）输入：s = "4193 with words"，输出：4193

    4）输入：s = "words and 987"，输出：0

    5）输入：s = "-91283472332"，输出：-2147483648。

1.解析：遍历

    1）遍历字符串，丢弃前导空格，并注意判断前导符号'+'、'-'。

    2）遇到数字累计计算即可，注意判断是否溢出。计算结束后注意返回正负。

    3）①初始版。正数、负数因取值绝对值范围不同，分开判断；②正数、负数统一起来判断。

2.代码

代码块
Java
class Solution {
    public int myAtoi(String s) {
        char[] array = s.toCharArray();
        int n = array.length;
        int res = 0;
        int index = 0;
        while (index < n && array[index] == ' ') {
            index ++;
        }
        int sign = 1;
        if (index < n) {
            if (array[index] == '-') {
                sign = -1;
                index ++;
            }
            else if (array[index] == '+') {
                sign = 1;
                index ++;
            }
        }
​
        while (index < n && isValid(array[index])) {
            int digit = array[index] - '0';
            if (res > Integer.MAX_VALUE / 10 || (res == Integer.MAX_VALUE / 10 && digit > Integer.MAX_VALUE % 10)) {
                return sign == 1 ? Integer.MAX_VALUE : Integer.MIN_VALUE;
            }
            res = res * 10 + digit;
            index ++;
        }
        return sign * res;
    }
​
    private boolean isValid(char c) {
        return c >= '0' && c <= '9';     
    }
}
3.复杂度

    1）时：O(n)

    2）空：O(1)

[9. 回文数](https://leetcode-cn.com/problems/palindrome-number/)

#数字

1.题意

    1）判定整数x是否是回文数（从左向右读和从右向左读一样）。

    2）x范围[-2^31,2^31-1]。进阶：不可将其转换为字符串。

2.示例

    1）输入：x = 121，输出：true

    2）输入：x = -121，输出：false

    3）输入：x = 10，输出：false

    4）输入：x = -101，输出：false.

1.解析：数学-翻转一半数字

    1）执行循环：将x右侧位数逐一抹除，reverse的Num逐渐将抹除位添加在右侧。直到x<=reversedNumt=退出循环。

    2）最后判断：x==reversedNum || x == reversedNum / 10.

2.代码

代码块
Java
class Solution {
    public boolean isPalindrome(int x) {
        if (x == 0) {
            return true;
        }
        if (x < 0) {
            return false;
        }
        if (x % 10 == 0) {
            return false;
        }
        int a = x, b = 0;
        while (a > b) {
            int digit = a % 10;
            a /= 10;
            b = b * 10 + digit;
        }
        return a == b || a == b / 10;
    }
}
3.复杂度

    1）时：O(logN)

    2）空：O(1)

[10. 正则表达式匹配](https://leetcode-cn.com/problems/regular-expression-matching/)

#字符串

#动态规划

1.题意

    1）给定字符串s与模板p是否匹配。'.'元素匹配任意字符，'*'匹配0~n个前邻字符、且保证出现时前面可匹配到有效字符。

    2）s长度[1, 20]，p长度[1, 30]，s元素['a'~'z']，p元素['a'~'z'、'.'、'*']。

2.示例

    1）输入：s = "aa", p = "a"，输出：false

    2）输入：s = "aa", p = "a*"，输出：true

    3）输入：s = "ab", p = ".*"，输出：true。

1.1 解析：动态规划-递归

    1）建立boolean[m+1][n+1] dp。dp[i][j]表示「s中前i个元素、p中前j个元素」是否匹配。状态转移方程:

              ①p[j - 1] == '*'时。若『s[i - 1]、p[j - 2]』元素匹配，dp[i][j] = dp[i - 1][j] || dp[i][j - 2]；

                                         否则dp[i][j] = dp[i][j - 2]

              ②p[j - 1] != '*'时。若『s[i - 1]、p[j - 1]』元素匹配，dp[i][j] = dp[i - 1][j - 1]；

                                         否则为false。

    2）元素匹配包含两种情况：「s[i] == p[j] || p[j] == '.'」。

    3）边界条件：dp[0][0] = true。另外因为p中可能出现'*'元素，dp[0][j]也可能为true。

2.代码

代码块
Java
class Solution {
    //273→286
    public boolean isMatch(String s, String p) {
        int m = s.length();
        int n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
        
        for (int i = 0; i <= m; ++i) {         //答案
​
            for (int j = 1; j <= n; j ++) {
                if (p.charAt(j - 1) == '*') {
                    if (match(s, p, i - 1, j - 2)) {
                        dp[i][j] = dp[i - 1][j] || dp[i][j - 2];
                    }
                    else {
                        dp[i][j] = dp[i][j - 2];
                    }
                }
                else {
                    if (match(s, p, i - 1, j - 1)) {
                        dp[i][j] = dp[i - 1][j - 1];
                    }
​
                    else {
                        dp[i][j] = false;
                    }
                }
            }
        }
        return dp[m][n];
    }
​
    private boolean match(String s, String p, int i, int j) {
​
        if (i < 0) {        //答案
            return false;       //答案
        }                   //答案
​
        if (s.charAt(i) == p.charAt(j) || p.charAt(j) == '.') {
            return true;
        }
        else {
            return false;
        }
    }
​
}
​
代码块
Java
class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length();
        int n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
​
        for (int i = 0; i <= m; ++i) {
            for (int j = 1; j <= n; j ++) {
                if (p.charAt(j - 1) == '*') {
                    if (match(s, p, i - 1, j - 2)) {
                        dp[i][j] = dp[i - 1][j] || dp[i][j - 2];
                    }
                    else {
                        dp[i][j] = dp[i][j - 2];
                    }
                }
                else if (match(s, p, i - 1, j - 1)) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
            }
        }
        return dp[m][n];
    }
​
    private boolean match(String s, String p, int i, int j) {
        if (i < 0) {
            return false; 
        }
        return (s.charAt(i) == p.charAt(j) || p.charAt(j) == '.'); 
    }
}
​
3.复杂度

    1）时：O(m * n)

    2）空：O(m * n)

1.2 解析：动态规划-迭代

    ①boolean[m+1][n+1] dp。dp[i][j]代表s中前i个字符、p中前j个字符是否匹配。

    ②边界条件：I. dp[0][0] = true;

                      II. 若对2、4、6...j等偶数，p(j-1)均为"*"，则dp[0][j] = true;

    ③状态转移方程：

          I.  若s(i-1) == p(j-1) || p(j-1) == '.'时，dp[i][j] = dp[i-1][j-1];

          II. 若p(j-1) == '*'时：

                1.若s(i-1) ≠ p(j-2)，dp[i][j] = dp[i][j-2]

                2.若s(i-1) ＝ p(j-2)，dp[i][j] = dp[i][j-2] || dp[i-1][j]

2.代码

代码块
Java
class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length();
        int n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
​
        for (int j = 2; j <= n && p.charAt(j - 1) == '*'; j += 2) {
            dp[0][j] = true;
        }
​
        for (int i = 1; i <= m; i ++) {
            char c1 = s.charAt(i - 1);
            for (int j = 1; j <= n; j ++) {
                char c2 = p.charAt(j - 1);
                if (c2 == '.' || c2 == c1) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
                else if (c2 == '*') {
                    dp[i][j] = dp[i][j - 2];
                    char c3 = p.charAt(j - 2);
                    if (c3 == '.' || c3 == c1) {
                        dp[i][j] |= dp[i - 1][j];
                    }
                }
            }
        }
        return dp[m][n];
    }
}
​
3.复杂度

    ①时：O(m * n)

    ②空：O(m * n)

1.题意

    ①

    ②

    ③

2.示例

    ①

    ②

    ③

1.解析：

    ①

    ②

    ③

2.代码

代码块
Java
​
​
​
​
3.复杂度

    ①时：O()

    ②空：O()

