# Command-line build, independent of STM32CubeIDE.
TARGET := mcu_firmware
BUILD  := build
PREFIX ?= arm-none-eabi-
CC     := $(PREFIX)gcc
HAL    := Drivers/STM32F0xx_HAL_Driver
LD     := STM32F042F6PX_FLASH.ld

SRCS := $(wildcard Core/Src/*.c) $(wildcard $(HAL)/Src/*.c)
ASMS := $(wildcard Core/Startup/*.s)
OBJS := $(SRCS:%.c=$(BUILD)/%.o) $(ASMS:%.s=$(BUILD)/%.o)

CPU    := -mcpu=cortex-m0 -mthumb
CFLAGS := $(CPU) -std=gnu11 -Os -g3 -Wall -ffunction-sections -fdata-sections \
          -DUSE_HAL_DRIVER -DSTM32F042x6 -MMD -MP \
          -ICore/Inc -I$(HAL)/Inc -I$(HAL)/Inc/Legacy \
          -IDrivers/CMSIS/Device/ST/STM32F0xx/Include -IDrivers/CMSIS/Include
LDFLAGS := $(CPU) -T$(LD) --specs=nano.specs -Wl,--gc-sections \
           -Wl,-Map=$(BUILD)/$(TARGET).map

.PHONY: all clean flash-dfu
all: $(BUILD)/$(TARGET).bin

$(BUILD)/$(TARGET).elf: $(OBJS) $(LD)
	$(CC) $(LDFLAGS) $(OBJS) -o $@
	$(PREFIX)size $@

$(BUILD)/$(TARGET).bin: $(BUILD)/$(TARGET).elf
	$(PREFIX)objcopy -O binary $< $@

$(BUILD)/%.o: %.c
	@mkdir -p $(@D)
	$(CC) $(CFLAGS) -c $< -o $@

$(BUILD)/%.o: %.s
	@mkdir -p $(@D)
	$(CC) $(CPU) -g3 -c $< -o $@

# Hold BOOT1 while resetting or plugging in USB first.
flash-dfu: $(BUILD)/$(TARGET).bin
	dfu-util -a 0 -s 0x08000000:leave -D $<

clean:
	rm -rf $(BUILD)

-include $(OBJS:.o=.d)
