import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

/**
 * AssignmentTwo 类 - 整合所有 part 演示方法，main 方法一键运行所有功能
 * 包含：partOne ~ partSeven 方法，覆盖基础语法、集合、IO、导入功能等演示
 */
public class AssignmentTwo {

    // ====================== 演示方法 1：基础语法（示例） ======================
    public void partOne() {
        System.out.println("\n====================== PART 1：基础语法演示 ======================");
        // 示例：变量、循环、条件判断
        int a = 10, b = 20;
        System.out.println("变量运算：a + b = " + (a + b));
        for (int i = 1; i <= 3; i++) {
            System.out.println("循环输出：i = " + i);
        }
        System.out.println("条件判断：" + (a > b ? "a 大于 b" : "a 小于等于 b"));
    }

    // ====================== 演示方法 2：集合操作（示例） ======================
    public void partTwo() {
        System.out.println("\n====================== PART 2：集合操作演示 ======================");
        List<String> list = new ArrayList<>();
        list.add("Java");
        list.add("Python");
        list.add("C++");
        System.out.println("集合元素：" + list);
        System.out.println("遍历集合：");
        for (String lang : list) {
            System.out.println("- " + lang);
        }
    }

    // ====================== 演示方法 3：方法调用与参数（示例） ======================
    public void partThree() {
        System.out.println("\n====================== PART 3：方法调用演示 ======================");
        int result = calculateSum(5, 8);
        System.out.println("自定义方法计算：5 + 8 = " + result);
        printInfo("张三", 25);
    }

    // 辅助方法：计算两数之和
    private int calculateSum(int x, int y) {
        return x + y;
    }

    // 辅助方法：打印信息
    private void printInfo(String name, int age) {
        System.out.println("用户信息：姓名=" + name + "，年龄=" + age);
    }

    // ====================== 演示方法 4：异常处理（示例） ======================
    public void partFour() {
        System.out.println("\n====================== PART 4：异常处理演示 ======================");
        try {
            int num = Integer.parseInt("abc");
            System.out.println("转换结果：" + num);
        } catch (NumberFormatException e) {
            System.err.println("异常捕获：数字格式转换失败 → " + e.getMessage());
        } finally {
            System.out.println("finally 块：无论是否异常都会执行");
        }
    }

    // ====================== 演示方法 5：数组操作（示例） ======================
    public void partFive() {
        System.out.println("\n====================== PART 5：数组操作演示 ======================");
        int[] nums = {1, 3, 5, 7, 9};
        System.out.println("数组长度：" + nums.length);
        System.out.println("数组元素遍历：");
        for (int i = 0; i < nums.length; i++) {
            System.out.println("索引 " + i + "：" + nums[i]);
        }
        // 数组求和
        int sum = 0;
        for (int num : nums) {
            sum += num;
        }
        System.out.println("数组元素总和：" + sum);
    }

    // ====================== 演示方法 6：字符串操作（示例） ======================
    public void partSix() {
        System.out.println("\n====================== PART 6：字符串操作演示 ======================");
        String str = "  Hello Java World!  ";
        System.out.println("原字符串：'" + str + "'");
        System.out.println("去除空格：'" + str.trim() + "'");
        System.out.println("转大写：" + str.toUpperCase().trim());
        System.out.println("分割字符串：");
        String[] parts = str.trim().split(" ");
        for (String part : parts) {
            System.out.println("- " + part);
        }
    }

    // ====================== 演示方法 7：导入功能（核心） ======================
    // 导入数据模型：用户信息
    static class User {
        private String id;
        private String name;
        private int age;

        public User(String id, String name, int age) {
            this.id = id;
            this.name = name;
            this.age = age;
        }

        @Override
        public String toString() {
            return "User{id='" + id + "', name='" + name + "', age=" + age + "}";
        }
    }

    public void partSeven() {
        System.out.println("\n====================== PART 7：导入功能演示 ======================");
        // 导入文件路径（项目根目录下的 user_data.txt）
        String importFilePath = "user_data.txt";
        List<User> importedUsers = new ArrayList<>();

        System.out.println("开始从文件导入数据：" + importFilePath);
        try (BufferedReader br = new BufferedReader(new FileReader(importFilePath))) {
            String line;
            br.readLine(); // 跳过表头

            while ((line = br.readLine()) != null) {
                String[] parts = line.split(",");
                if (parts.length != 3) {
                    System.err.println("⚠️ 数据格式错误，跳过该行：" + line);
                    continue;
                }

                String userId = parts[0].trim();
                String userName = parts[1].trim();
                int userAge;
                try {
                    userAge = Integer.parseInt(parts[2].trim());
                } catch (NumberFormatException e) {
                    System.err.println("⚠️ 年龄格式错误，跳过该行：" + line + " → " + e.getMessage());
                    continue;
                }

                importedUsers.add(new User(userId, userName, userAge));
            }

            // 输出导入结果
            System.out.println("\n✅ 导入完成！成功导入 " + importedUsers.size() + " 条有效数据：");
            for (User user : importedUsers) {
                System.out.println("  - " + user);
            }

        } catch (IOException e) {
            System.err.println("\n❌ 导入失败！原因：" + e.getMessage());
            System.err.println("  请检查文件是否存在，或路径是否正确。");
        } catch (Exception e) {
            System.err.println("\n❌ 导入过程中发生未知错误：" + e.getMessage());
            e.printStackTrace();
        }
    }

    // ====================== 主方法：一键运行所有演示方法 ======================
    public static void main(String[] args) {
        System.out.println("========== AssignmentTwo 所有功能演示开始 ==========");

        // 创建类实例
        AssignmentTwo assignment = new AssignmentTwo();

        // 按顺序调用所有 part 方法
        assignment.partOne();   // 基础语法
        assignment.partTwo();   // 集合操作
        assignment.partThree(); // 方法调用
        assignment.partFour();  // 异常处理
        assignment.partFive();  // 数组操作
        assignment.partSix();   // 字符串操作
        assignment.partSeven(); // 导入功能

        System.out.println("\n========== AssignmentTwo 所有功能演示结束 ==========");
    }
}
