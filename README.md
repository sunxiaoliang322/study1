# study1
using System;
using S7.Net;

namespace SiemensS71500Communication
{
    class Program
    {
        // 全局PLC对象（建议写成单例，实际项目中使用）
        private static Plc _plc;

        static void Main(string[] args)
        {
            // ==================== 1. 配置PLC连接参数 ====================
            string plcIp = "192.168.0.1"; // 你的S7-1500 IP地址
            CpuType cpuType = CpuType.S71500; // 指定CPU型号为1500

            try
            {
                // ==================== 2. 创建PLC对象并连接 ====================
                _plc = new Plc(cpuType, plcIp, 0, 1);
                _plc.Open();

                // 判断是否连接成功
                if (_plc.IsConnected)
                {
                    Console.WriteLine("✅ 成功连接到西门子S7-1500 PLC！");
                }
                else
                {
                    Console.WriteLine("❌ PLC连接失败！");
                    return;
                }

                // ==================== 3. 读取PLC数据（示例） ====================
                ReadPlcData();

                // ==================== 4. 写入PLC数据（示例） ====================
                WritePlcData();

                // 再次读取，验证写入结果
                Console.WriteLine("\n===== 写入后再次读取 =====");
                ReadPlcData();
            }
            catch (Exception ex)
            {
                Console.WriteLine($"异常：{ex.Message}");
            }
            finally
            {
                // ==================== 5. 关闭连接 ====================
                if (_plc != null && _plc.IsConnected)
                {
                    _plc.Close();
                    Console.WriteLine("\n✅ 已断开PLC连接");
                }

                Console.ReadLine();
            }
        }

        /// <summary>
        /// 读取PLC数据
        /// </summary>
        static void ReadPlcData()
        {
            try
            {
                // 读取方式1：直接使用 地址字符串（最简单）
                // 支持：I、Q、M、DB块
                // 格式：DBX.DBX起始地址.位  / DBW / DBD

                // 1. 读取 DB1.DBX0.0 （bool 类型）
                bool db1Bool = (bool)_plc.Read("DB1.DBX0.0");
                Console.WriteLine($"DB1.DBX0.0 = {db1Bool}");

                // 2. 读取 DB1.DBW2 （int16 短整型）
                short db1Int = (short)_plc.Read("DB1.DBW2");
                Console.WriteLine($"DB1.DBW2 = {db1Int}");

                // 3. 读取 DB1.DBD4 （int32 整型）
                int db1DInt = (int)_plc.Read("DB1.DBD4");
                Console.WriteLine($"DB1.DBD4 = {db1DInt}");

                // 4. 读取 DB1.DBD8 （float 浮点数/实数）
                float db1Real = (float)_plc.Read("DB1.DBD8");
                Console.WriteLine($"DB1.DBD8 = {db1Real}");

                // 5. 读取 M区 中间寄存器
                bool m0_0 = (bool)_plc.Read("M0.0");
                Console.WriteLine($"M0.0 = {m0_0}");

                // 6. 读取 输入I区 / 输出Q区
                bool i0_0 = (bool)_plc.Read("I0.0");
                bool q0_0 = (bool)_plc.Read("Q0.0");
                Console.WriteLine($"I0.0 = {i0_0} , Q0.0 = {q0_0}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"读取失败：{ex.Message}");
            }
        }

        /// <summary>
        /// 写入PLC数据
        /// </summary>
        static void WritePlcData()
        {
            try
            {
                Console.WriteLine("\n===== 开始写入数据 =====");

                // 1. 写入 bool → DB1.DBX0.0
                _plc.Write("DB1.DBX0.0", true);
                Console.WriteLine("写入 DB1.DBX0.0 = true");

                // 2. 写入 short → DB1.DBW2
                _plc.Write("DB1.DBW2", (short)1234);
                Console.WriteLine("写入 DB1.DBW2 = 1234");

                // 3. 写入 int → DB1.DBD4
                _plc.Write("DB1.DBD4", 98765);
                Console.WriteLine("写入 DB1.DBD4 = 98765");

                // 4. 写入 float → DB1.DBD8
                _plc.Write("DB1.DBD8", 3.1415f);
                Console.WriteLine("写入 DB1.DBD8 = 3.1415");

                // 5. 写入 M区
                _plc.Write("M0.0", true);
                Console.WriteLine("写入 M0.0 = true");

                // 6. 写入 Q区
                _plc.Write("Q0.0", true);
                Console.WriteLine("写入 Q0.0 = true");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"写入失败：{ex.Message}");
            }
        }
    }
}
