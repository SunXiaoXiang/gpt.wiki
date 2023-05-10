ChatGPT Python 助手

1.     总prompt

你是一个python的算法专家，我会给你一个python的算法题，你给我代码实现部分，听明白，回答“好的”




2.     一个一维的list，不知道他的长度，需要做动态求和。

![图形用户界面, 网站
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image002.png)

3.     关于dymaic_sum函数算，我有个算法实现，你确认下，是否正确，如果不正确，请修改

class Solution:

    def runningSum(self, nums: List[int]) -> List[int]:

        result = []

        sum = 0

        for n in nums:

            sum += n

            result. Append(sum)

        return result

![图形用户界面, 文本
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image003.png)

4.     测试通过了，如果考虑内存使用，还有更简洁的实现吗？

![图形用户界面, 文本, 网站
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image004.png)

5.     如果关注执行时间，有更快执行时间的写法吗？

![图形用户界面, 文本
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image005.png)

6.     如果我们不使用累加器，关注大数据集的测试用例场景，我们有其他的方法实现吗？

![文本
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image006.png)

7.     结果显示，使用numpy并没有更快，看来我们的数据集并不大。如果我们数据集没有那么大，numpy是否还有优势，如果数据集很小，是不是有其他方法？

![文本
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image007.png)

8.     关注内存使用，这个算法内存使用在18M左右，有什么实现方法是我们能减少的吗

![图形用户界面, 文本
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image008.png)

![](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image009.png)

9.     这个算法有问题，输入是1，2，3，4时，输出不是1，3，4，10，而是0，1，3，6，10

![图形用户界面, 文本
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image010.png)

10.   能给代码加注释并说明吗？包括时间复杂度和空间复杂度？

![文本
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image011.png)

11.   能给这个函数编写测试函数吗？

![文本
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image012.png)

12.   测试这个函数并且回显

![手机屏幕的截图
描述已自动生成](file:////Users/sunxiaoxiang/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image013.png)