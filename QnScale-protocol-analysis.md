
service: "ffe0"
characteristic: "ffe1"
properties: ["Notify"]
descriptors: [{…}]
__proto__: Object
8:
service: "ffe0"
characteristic: "ffe2"
properties: ["Indicate"]
descriptors: [{…}]
__proto__: Object
9:
service: "ffe0"
characteristic: "ffe3"
properties: (2) ["WriteWithoutResponse", "Write"]
__proto__: Object
10:
service: "ffe0"
characteristic: "ffe4"
properties: (2) ["WriteWithoutResponse", "Write"]
__proto__: Object
11:
service: "ffe0"
characteristic: "ffe5"
properties: (2) ["WriteWithoutResponse", "Write"]





==> 12 0F 15 25 DC 33 EB D4 E2 1C 01 1B 00 03 46  
cond: data[0]==0x12 && len(data) >=15

0 : cmdid
1 : length
2 : scaleType

9 : scaleVersion

11: bleVersion

10 :
    bit 0 - weightRatio : 1->X100, 0->X10
    bit 1 - isSupportJin
    bit 2 - isSupportSt

scaleType = data[2] //0x15==21
scaleVersion = data[9] // 0x1c == 28
bleVersion = data[11] // 0x1b == 27

weightRatio = (data[10] & 1) == 1 ? 100.0D : 10.0D;

case 18:
            this.scaleType = ConvertUtils.byte2Int(data[2]);
            if (data.length < 15) {
                return;
            }

            if (!this.hasSendStartMeasure && this.mBleState == 1) {
                this.hasSendStartMeasure = true;
                this.changeMeasureState(5);
            }

            this.scaleVersion = data[9];
            this.bleVersion = data[11];
            this.mScaleInfo.setBleVersion(this.bleVersion);
            this.mScaleInfo.setScaleVersion(this.scaleVersion);
            RealScaleInfoListener listener = RealScaleInfoManager.getInstance().getRealScaleInfoListener();
            if (listener != null) {
                listener.onScaleInfo(this.mScaleInfo);
            }

            this.weightRatio = (data[10] & 1) == 1 ? 100.0D : 10.0D;
            BleScaleConfig bleScaleConfig = ScaleConfigManager.getInstance().getScaleConfig();
            targetUnit = bleScaleConfig == null ? 1 : bleScaleConfig.getScaleUnit();
            interval = bleScaleConfig == null ? 16 : bleScaleConfig.getLightInterval();
            this.isSupportJin = (data[10] >> 1 & 1) == 1;
            this.isSupportSt = (data[10] >> 2 & 1) == 1;
            if (this.scaleType == 255) {
                this.isSupportBattery = (data[10] >> 4 & 1) == 1;
                this.isSupportHeart = (data[10] >> 5 & 1) == 1;
                this.isSupportHeartModify = (data[12] >> 6 & 1) == 1;
            }

            this.callback.getWriteScaleModel(this.mScale.getMac(), this.mScale.getModelId());
            this.callback.isHeartRateScale(this.isHeartRateScale());
            this.setScaleConfig(uuid, targetUnit, interval);
            if (this.scaleType != 32 && !this.isSupportBattery) {
                this.callback.onGetBatteryInfo(-1);
            } else {
                QNLogUtils.log(new Object[]{"QNDecoderImpl", "充电款秤"});
                this.mHandler.postDelayed(new Runnable() {
                    public void run() {
                        QNLogUtils.log(new Object[]{"QNDecoderImpl", "发送读取命令"});
                        QNDecoderImpl.this.callback.readBattery(uuid);
                    }
                }, 100L);
            }

            if (!this.callback.isHoltek()) {
                this.mHandler.postDelayed(new Runnable() {
                    public void run() {
                        byte[] timeCmd = CmdBuilder.builderTimeCmd(QNDecoderImpl.this.scaleType, QNDecoderImpl.this.currentTime);
                        QNDecoderImpl.this.callback.onWriteBleData(uuid, timeCmd);
                    }
                }, 300L);
            }

            this.currentTime = System.currentTimeMillis();
            break;.


<== 13 09 15 01 10 AC 1E 00 0C (8+1)
* device config
byte[] cmd = CmdBuilder.buildCmd(19, this.scaleType, new int[]{unit, interval, this.mUser.getHeight(), this.mUser.calcAge(), this.mUser.getGender() == 1 ? 0 : 1});
cmd : 0x13
count: 0x09 9 (nubmer of arguments + 4)
scaleType : 0x15 21
unit : 0x01 1 = kg?
interval : 0x10 16
height: 0xac 172
age: 0x1e 30
gender: 1(male), 0 (female)
checksum : sum all previous bytes 0c



==> 14 0B 15 00 00 01 00 00 00 00 35  (10+1)
* kind of ack? actually read nothing.
case 20:
            if (this.callback.isHoltek()) {
                readyStoreCmd = CmdBuilder.builderTimeCmd(this.scaleType, this.currentTime);
                this.callback.onWriteBleData(uuid, readyStoreCmd);
            }
            break;

<== 20 08 15 7A 1C A6 25 9E (7+1)
* time config
0 : cmd 0x20 32
1 : legnth 0x08 8 (4+4) 
2 : deviceType 0x15 21
3~6: time  7A 1C A6 25 631649564
7 : checksum

date.getmilliis() - 946652400. little endian
for(int i = 0; i < timeData.length; ++i) {
  timeData[i] = (int)(differ >> i * 8) & 255;
}

1578305564

public static int[] builderTimeData(long millis) {
        long differ = millis / 1000L - 946656000L;
        int[] timeData = new int[4];

        for(int i = 0; i < timeData.length; ++i) {
            timeData[i] = (int)(differ >> i * 8) & 255;
        }

        return timeData;
    }

==> 21 05 15 01 3C
0 : cmd 21
read nothing
write 0x22 with empty int

<== 22 04 15 3B


==> 23 14 15 [03 01 | 04 05 00 00 18 | 5B 00 00 00 00 | 00 00 00 00]  CC 
cmd 0x23 35
length 14
type 15

(9~10) weight = 0x185b 6235
(5~8) differtime
(11~12) r50 = 00 00
(13~14) r500 
(15) heartrate //ignore it
(16~17) leftWeight

case 35:
            weight = this.decodeWeight(ConvertUtils.bytes2Int(data[9], data[10]), this.weightRatio);
            if (weight == 0.0D) {
                return;
            }

            long differTime = 0L;

            for(resistance500 = 0; resistance500 < 4; ++resistance500) {
                differTime |= ((long)data[resistance500 + 5] & 255L) << resistance500 * 8;
            }

            long now = System.currentTimeMillis();
            long millis = (946656000L + differTime) * 1000L;
            if (now < millis || now - millis > 31536000000L) {
                return;
            }

            int resistance50 = ConvertUtils.bytes2Int(data[11], data[12]);
            int resistance500 = ConvertUtils.bytes2Int(data[13], data[14]);
            BleScaleData scaleData = this.buildData(weight, new Date(millis), resistance50, resistance500, false);
            if (this.isHeartRateScale()) {
                int heartRate = data[15] & 255;
                scaleData.setHeartRate(heartRate);
            }

            if (data[1] == 14) {
                double leftWeight = this.decodeWeight(ConvertUtils.bytes2Int(data[16], data[17]), this.weightRatio);
                scaleData.setLeftWeight(leftWeight);
            }

            ScaleMeasuredBean bean = this.buildBean(scaleData, this.mUser);
            this.storeList.add(bean);
            QNLogUtils.log(new Object[]{"QNDecoderImpl", "storeList:" + this.storeList.size()});
            if (data[3] == data[4] && this.storeList.size() > 0) {
                this.callback.onGetStoreData(this.storeList);
            }
            break;







==>10 0B 15 02 76 | 00 00 00 00 00 A8  

(5) fixed : 00 (fluctuating) // 01 (fixed?) // 02 fixed+alpha. ignore it
(11~12) leftWeight = (only when length is 14)

==> 10 0B 15 17 FC 01 00 00 00 00 44 
(6~7) targetUnit : 0 
(8~9) interval : 0

case 16:
            weight = this.decodeWeight(ConvertUtils.bytes2Int(data[3], data[4]), this.weightRatio);
            if (data[5] == 0) {
                this.changeMeasureState(6);
                this.lastRealTimeWeight = weight;
                this.lastRealTimeWeightTime = System.currentTimeMillis();
                double leftWeight = 0.0D;
                if (data[1] == 14) {
                    leftWeight = this.decodeWeight(ConvertUtils.bytes2Int(data[11], data[12]), this.weightRatio);
                }

                this.callback.onGetRealTimeWeight(weight, leftWeight);
                this.mHandler.removeCallbacks(this.measureResistanceAction);
                if (weight > 0.0D) {
                    this.mHandler.postDelayed(this.measureResistanceAction, 1500L);
                }
            } else {
                byte[] receiveCmd;
                if (data[5] == 1) {
                    if (!this.isHeartRateScale()) {
                        receiveCmd = CmdBuilder.buildOverCmd(this.scaleType, 16);
                        this.callback.onWriteScaleData(uuid, receiveCmd);
                    }

                    targetUnit = ConvertUtils.bytes2Int(data[6], data[7]);
                    interval = ConvertUtils.bytes2Int(data[8], data[9]);
                    boolean hasMeasuredResistance = false;
                    if (this.lastRealTimeWeight == weight && System.currentTimeMillis() - this.lastRealTimeWeightTime >= 4500L) {
                        hasMeasuredResistance = true;
                    }

                    QNLogUtils.logAndWrite(new Object[]{"QNDecoderImpl", "本次测量时是否有完整的阻抗测量：" + hasMeasuredResistance});
                    BleScaleData scaleData = this.buildData(weight, Calendar.getInstance().getTime(), targetUnit, interval, hasMeasuredResistance);
                    if (data[1] == 14) {
                        double leftWeight = this.decodeWeight(ConvertUtils.bytes2Int(data[11], data[12]), this.weightRatio);
                        scaleData.setLeftWeight(leftWeight);
                    }

                    BleUser user = this.buildUser(data);
                    ScaleMeasuredBean bean = this.buildBean(scaleData, user);
                    if (!this.isHeartRateScale()) {
                        if (this.mBleState != 9) {
                            this.changeMeasureState(9);
                            this.callback.onGetData(bean);
                        }
                    } else {
                        this.changeMeasureState(8);
                        this.callback.onNeedSetFatAndBmiLevel(uuid, bean);
                    }

                    this.callback.getStableWeightData(weight);
                } else if (data[5] == 2) {
                    receiveCmd = CmdBuilder.buildOverCmd(this.scaleType, 16);
                    this.callback.onWriteScaleData(uuid, receiveCmd);
                    interval = ConvertUtils.bytes2Int(data[6], data[7]);
                    resistance500 = ConvertUtils.bytes2Int(data[8], data[9]);
                    boolean hasMeasuredResistance = false;
                    if (this.lastRealTimeWeight == weight && System.currentTimeMillis() - this.lastRealTimeWeightTime >= 4500L) {
                        hasMeasuredResistance = true;
                    }

                    QNLogUtils.logAndWrite(new Object[]{"QNDecoderImpl", "本次测量时是否有完整的阻抗测量：" + hasMeasuredResistance});
                    BleScaleData scaleData = this.buildData(weight, Calendar.getInstance().getTime(), interval, resistance500, hasMeasuredResistance);
                    if (data[1] == 14) {
                        double leftWeight = this.decodeWeight(ConvertUtils.bytes2Int(data[11], data[12]), this.weightRatio);
                        scaleData.setLeftWeight(leftWeight);
                    }

                    int heartRate = data[10] & 255;
                    scaleData.setHeartRate(heartRate);
                    BleUser user = this.buildUser(data);
                    ScaleMeasuredBean bean = this.buildBean(scaleData, user);
                    if (this.mBleState != 9) {
                        this.changeMeasureState(9);
                        this.callback.onGetData(bean);
                    }
                }
            }
            break;

targetUnit, interval == res50, res500
protected BleScaleData buildData(double allWeight, Date measureDate, int resistance50, int resistance500, boolean hasMeasuredResistance) {
        BleScaleData data = new BleScaleData();
        data.setHasMeasured(hasMeasuredResistance);
        data.setWeight(allWeight);
        data.setMeasureTime(measureDate);
        data.setResistance50(resistance50);
        data.setResistance500(resistance500);
        data.setTrueResistance50(resistance50);
        data.setTrueResistance500(resistance500);
        data.setMac(this.mScale.getMac());
        data.setMethod(this.mScale.getAlgorithm());
        return data;
    }

