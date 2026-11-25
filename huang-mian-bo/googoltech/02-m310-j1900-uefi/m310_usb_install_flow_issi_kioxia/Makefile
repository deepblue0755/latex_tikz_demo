.DEFAULT_GOAL := all

TARGET     := m310_usb_install_flow
BUILD_DIR  := build
COLOR_MODE ?= color
DPI        ?= 600
XELATEX    ?= xelatex
PDFTOPPM   ?= pdftoppm

ifeq ($(COLOR_MODE),color)
  BLACK_WHITE := 0
  OUTPUT := $(TARGET)
else ifeq ($(COLOR_MODE),bw)
  BLACK_WHITE := 1
  OUTPUT := $(TARGET)_bw
else
  $(error COLOR_MODE must be color or bw)
endif

PDF := $(BUILD_DIR)/$(OUTPUT).pdf
PNG := $(BUILD_DIR)/$(OUTPUT).png

.PHONY: all pdf png clean
all: pdf png
pdf: $(PDF)
png: $(PNG)

$(BUILD_DIR):
	mkdir -p "$@"

$(PDF): $(TARGET).tex Makefile | $(BUILD_DIR)
	$(XELATEX) -interaction=nonstopmode -halt-on-error -output-directory="$(BUILD_DIR)" -jobname="$(OUTPUT)" '\def\BlackWhite{$(BLACK_WHITE)}\input{$(TARGET).tex}'

$(PNG): $(PDF)
	$(PDFTOPPM) -png -r $(DPI) -f 1 -l 1 -singlefile "$<" "$(@:.png=)"

clean:
	rm -rf "$(BUILD_DIR)"
