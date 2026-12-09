BUILD_DIR := build
TEX_MAIN  := main.tex
TARGET    := knowledge_asset_model
PDF_OUT   := $(BUILD_DIR)/$(TARGET).pdf
PNG_OUT   := $(BUILD_DIR)/knowledge_asset_model.png

LATEX := xelatex
LATEX_FLAGS := -interaction=nonstopmode -halt-on-error -output-directory=$(BUILD_DIR) -jobname=$(TARGET)

.PHONY: all help clean preview

all: $(PDF_OUT)

help:
	@echo "Targets:"
	@echo "  make        - build $(PDF_OUT)"
	@echo "  make all    - same as make"
	@echo "  make clean  - remove build artifacts"
	@echo "  make preview- create PNG preview from PDF"

$(PDF_OUT): $(TEX_MAIN)
	@mkdir -p $(BUILD_DIR)
	$(LATEX) $(LATEX_FLAGS) $(TEX_MAIN)
	$(LATEX) $(LATEX_FLAGS) $(TEX_MAIN)

preview: $(PDF_OUT)
	pdftocairo -png -singlefile $(PDF_OUT) $(BUILD_DIR)/knowledge_asset_model

clean:
	rm -rf $(BUILD_DIR)
