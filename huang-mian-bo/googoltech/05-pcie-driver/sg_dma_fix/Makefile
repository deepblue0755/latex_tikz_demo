# XeLaTeX/TikZ, one color switch; outputs stay in build/.
XELATEX ?= xelatex
COLOR_MODE ?= color
BUILD_DIR := build
TARGET := $(BUILD_DIR)/sg_dma_patch04a_REV002_$(COLOR_MODE).pdf
SOURCES := main.tex figures/before.tex figures/after.tex figures/multichannel.tex

ifneq ($(filter $(COLOR_MODE),color bw),$(COLOR_MODE))
$(error COLOR_MODE must be color or bw)
endif

.PHONY: all both clean
all: $(TARGET)

$(TARGET): $(SOURCES) Makefile
	mkdir -p $(BUILD_DIR)
	$(XELATEX) -interaction=nonstopmode -halt-on-error \
		-output-directory=$(BUILD_DIR) -jobname=sg_dma_patch04a_REV002_$(COLOR_MODE) \
		'\def\ColorMode{$(COLOR_MODE)}\input{main.tex}'

both:
	$(MAKE) COLOR_MODE=color
	$(MAKE) COLOR_MODE=bw

clean:
	rm -rf $(BUILD_DIR)
