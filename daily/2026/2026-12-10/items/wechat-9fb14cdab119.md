---
title: MATLAB 科研绘图美化教程：折线图、误差棒、柱状图等常见图表的专业配色与属性设置
url: https://mp.weixin.qq.com/s/nk4gFhyGbDt2ddzugOsSOg?nwr_flag=1#wechat_redirect
source: wechat
author: slandarer随笔
published: 2026-11-01 23:28
relevance: 4
tags:
- 微信
- MATLAB
- 科研绘图
- 数据可视化
- 论文配图
- 代码教程
valid: true
analyzer: llm
processed_at: '2026-12-26T19:11:43'
---

# MATLAB 科研绘图美化教程：折线图、误差棒、柱状图等常见图表的专业配色与属性设置

> 通过统一配色、字体、线宽与网格等属性，把 MATLAB 默认工业风图表改成专业科研风格。

来源：[wechat](https://mp.weixin.qq.com/s/nk4gFhyGbDt2ddzugOsSOg?nwr_flag=1#wechat_redirect) · 作者：slandarer随笔 · 发布：2026-11-01 23:28 · 相关度：★★★★☆

标签：`微信` `MATLAB` `科研绘图` `数据可视化` `论文配图` `代码教程`

## 摘要

文章面向科研绘图场景，指出 MATLAB 默认图形属性偏工业风，但图形对象属性高度可自定义且命名一致，掌握套路即可显著提升美观度。作者以折线图、误差棒、曲线拟合、面积图、柱状图、带误差棒柱状图、带误差棒与散点柱状图、曲面图、填充等高线图、相关性热图、无向网络图为例，逐一给出原始数据、默认绘图代码与美化后代码。核心手法包括：自定义 RGB 配色列表、设置 Times New Roman 字体与字号、加粗线条与标记、稀疏化标记点、开启虚线网格并降低透明度、用 LaTeX 解释器渲染图例与标题、在拟合图中标注 R² 与 p 值、在热图中叠加显著性星号等。文末提供 Gitee 代码仓库。

## 要点

- 统一使用自定义 RGB 配色列表（如 [102,173,194; 36,59,66; 232,69,69] 等）替代默认配色，是提升观感的首要手段。
- 通过 set(ax, ...) 统一设置 FontName 为 Times New Roman、FontSize 14~15、LineWidth 1.5、TickLength、GridLineStyle 与 GridAlpha 等坐标区属性。
- 折线图用 MarkerIndices 控制标记稀疏度，避免数据点过密；图例与标题使用 Interpreter 为 latex 渲染数学公式。
- 曲线拟合图用 fitlm 与 predict 计算 95% 置信带，用 fill 绘制半透明阴影，并在图中标注 R² 与 p 值。
- 柱状图系列通过循环设置 bHdl(k).FaceColor，并配合 errorbar 与抖动散点（jitter）展示分布。
- 热图用 imagesc 加 clim([-1,1]) 与插值加密 colormap，并按 p<0.05/0.01/0.001 叠加 *、**、*** 显著性标记。
- 网络图用 degree 计算节点度数，映射 MarkerSize 与 NodeCData，并用 winter 配色。
- 全部示例代码汇总在 Gitee 仓库 slandarer/matlab-bsx。

## 提取正文

请尊重原创劳动成果

转载请注明本文链接

及文章作者：slandarer

一个偏基础的教程，大家使用 MATLAB 进行绘图的时候，总是会感觉绘制效果浓眉大眼的(土土的)，这主要是因为 MATLAB 的默认属性就偏工业风(土土的)，但 MATLAB 的图形对象的属性可高度自定义，且不同图形对象的属性名称几乎是一样的，因此只要掌握好套路，就能让 MATLAB 画出花里胡哨的图，例如：

要是这篇看的人多的话会出第二期的\~

# 正文

## 折线图

### 原始数据

```
x = linspace(0, 2*pi, 100);
y1 = sin(2.*x);
y2 = cos(2.*x).*x./pi;
y3 = x.*(x - 3).*(x - 4)./10;
```
### 默认绘图效果

```
plot(x, [y1; y2; y3])
axis([0, 2*pi, -1.5, 1.5])
```
### 不烧心画法

```
% 设置折线图的通用属性：标记线条粗细、折线粗细、标记大小 \ 配色
props = {'MarkerEdgeColor','w', 'LineWidth',2, 'MarkerSize',12};
CList = [102,173,194; 36,59,66; 232,69,69; 194,148,102; 54,43,33]./255;
hold on; % 下面的 MarkerIndices 是为了让标记不会太密集所以每隔 4、5 个数据点选一个做标记
plot(x, y1, 'Color',CList(1,:), 'Marker','o', 'MarkerIndices',1:4:100, 'MarkerFaceColor',CList(1,:), props{:})
plot(x, y2, 'Color',CList(2,:), 'Marker','s', 'MarkerIndices',4:4:100, 'MarkerFaceColor',CList(2,:), props{:})
plot(x, y3, 'Color',CList(3,:), 'Marker','^', 'MarkerIndices',5:5:100, 'MarkerFaceColor',CList(3,:), props{:})
ax = gca; % Get current axes
% 设置坐标区域属性：字体、刻度、边框、网格、坐标范围
set(ax, 'FontSize',14, 'FontName','Times New Roman', 'TickLength',[.002,.002], ...
    'LineWidth',1.5, 'XGrid','on', 'YGrid','on', 'GridLineStyle','--', ...
    'GridAlpha',.1, 'XLim',[0, 2*pi], 'YLim',[-1.5, 3], 'Box','on')
% 设置坐标轴标签及标题
set(ax.XLabel, 'String','X-Label', 'FontSize',15)
set(ax.YLabel, 'String','Y-Label', 'FontSize',15)
set(ax.Title, 'String','Plot Chart Title', 'FontSize',21)
% 设置图例
legend({'$\sin(2x)$','$x\cos(x)/\pi$', '$x(x-3)(x-4)/10$'}, ...
    'Interpreter','latex', 'FontSize',15, 'Location','northwest')
```
基本上只是改动了标签、配色、线条粗细就瞬间专业好多！

## 误差棒

### 原始数据

```
x = linspace(0, 1, 10);
Y = [x.*5 + rand([1, 10]);
     x.^2 - 2 + rand([1, 10]);
     sin(x.*5).*4 - x + rand([1, 10])];
err = [rand([1, 10]).*.8; rand([1, 10]).*.9; rand([1, 10]).*1.5];
```
### 默认绘图效果

```
hold on
for i = 1:size(Y, 1)
    errorbar(x, Y(i, :), err(i, :))
end
```
### 不烧心画法

```
% 设置配色、图例名词、标记形状
labels = compose('Data-%d', 1:size(Y, 1));
markers = {'o','s','^','v','<','>','p'};
hold on
    errorbar(x, Y(i, :), err(i, :), 'LineWidth',1.5, 'Marker',markers{i}, ...
        'MarkerSize',15, 'MarkerFaceColor',CList(i,:), 'Color',CList(i,:), ...
        'MarkerEdgeColor','w', 'CapSize',12)
end
    'GridAlpha',.05, 'XLim',[-.05, 1.05], 'Box','on')
% 设置坐标轴标签及标题
set(ax.Title, 'String','Errorbar Chart Title', 'FontSize',21)
% 设置图例
legend(labels, 'FontSize',15, 'Location','northwest')
```
## 曲线拟合

### 原始数据

```
x1 = rand([1, 50]).*1.5 + 2.1;
x2 = rand([1, 60]).*2 + 3.5;
x3 = rand([1, 55]).*3 + 4;
y1 = x1.*2.0 + 3 + rand(size(x1)).*9;
y2 = x2.*2.5 - 9 + rand(size(x2)).*7;
y3 = x3.*0.7 - 1 + rand(size(x3)).*5;
XX = {x1, x2, x3};
YY = {y1, y2, y3};
```
### 默认绘图效果

```
colors = lines(length(XX));
hold on
for i = 1:length(XX)
    % 绘制散点图
    scatter(XX{i}(:), YY{i}(:), 25, 'filled', 'CData',colors(i,:))
    % 曲线拟合和置信带计算
    mdl = fitlm(XX{i}(:), YY{i}(:));
    xq = linspace(min(XX{i}), max(XX{i}), 100).';
    [yq, ci] = predict(mdl, xq, 'Alpha',.05);
    % 绘制置信带阴影
    fill([xq; flipud(xq)], [ci(:,1); flipud(ci(:,2))], ...
        colors(i,:), 'EdgeColor', 'none', 'FaceAlpha', 0.5);
    % 绘制拟合曲线
    plot(xq, yq, 'LineWidth',1, 'Color',colors(i,:))
end
```
### 不烧心画法

```
% 配色
CList = [119,69,133; 56,108,155; 33,160,122]./255;
labels = compose('Data-%d', 1:length(XX)); % 等价于 labels = {'Data-1', 'Data-2', ...}
hold on
sHdl = gobjects(1, length(XX));
mdlInfo = labels;
    % 绘制散点图
    scatter(XX{i}(:), YY{i}(:),40, 'filled', 'CData',CList(i,:), ...
        'MarkerFaceAlpha',.6, 'MarkerEdgeColor',CList(i,:), 'MarkerEdgeAlpha',.9);
    % 曲线拟合和置信带计算
    % 存储拟合信息
    if mdl.ModelFitVsNullModel.Pvalue < 0.001
        mdlInfo{i} = [mdlInfo{i}, ': ', 'R^2=', num2str(mdl.Rsquared.Ordinary), ...
            ', p-value<0.001'];
    else
            ', p-value=', num2str(mdl.ModelFitVsNullModel.Pvalue, '%.3f')];
    end
    % 绘制置信带阴影
        CList(i,:), 'EdgeColor', 'none', 'FaceAlpha',.15);
    % 绘制拟合曲线
    plot(xq, yq, 'LineWidth',2.5, 'Color',CList(i,:))
end
% 设置坐标区域属性：字体、刻度、边框
% set(ax, 'FontSize',14, 'FontName','Times New Roman', 'TickLength',[.004,.002], ...
%     'LineWidth',1.5, 'Box','off', 'TickDir','out')
    'GridAlpha',.05, 'Box','on')
% 设置坐标轴标签及标题
set(ax.Title, 'String','Plot Chart with 95% Confidence Band Title', 'FontSize',21)
% 显示拟合信息
pos = [ax.XLim(2), ax.YLim(2)];
dy = diff(ax.YLim)./15;
    text(pos(1), pos(2) - (i - .5).*dy, [mdlInfo{i}, '  '], ...
        'FontSize',15, ...
        'HorizontalAlignment','right', 'VerticalAlignment','cap', ...
        'Color',CList(i,:))
end
```
## 面积图

### 原始数据

```
x = linspace(-8, 12, 100);
y1 = normpdf(x,  4, 6);
y2 = normpdf(x,  0, 1).*.5 + normpdf(x, 4, 2).*.5;
y3 = normpdf(x, -3, 2);
Y = [y1; y2; y3];
```
### 默认绘图效果

```
hold on
    area(x, Y(i, :), 'FaceAlpha',.8)
end
```
### 不烧心画法

```
CList = [232,69,69; 102,173,194; 36,59,66; 194,148,102; 54,43,33]./255;
hold on
    area(x, Y(i, :), 'FaceAlpha',.7, 'LineWidth',1.5, ...
        'EdgeColor',CList(i,:), 'FaceColor',CList(i,:))
end
    'GridAlpha',.1, 'Box','on')
% 设置坐标轴标签及标题
set(ax.Title, 'String','Area Chart Title', 'FontSize',21)
% 设置图例
legend({'N(4, 6^2)', '(N(0,1^2)+0.5N(4,2^2))/2', 'N(-3, 2^2)'}, ...
    'FontSize',15, 'Location','northeast')
```
## 柱状图

### 原始数据

```
Y = [6, 3, 4, 2, 1; 12, 6, 3, 2, 1;
     9, 5, 2, 2, 2;  7, 3, 1, 1, 0;
     5, 2, 2, 1, 1;  2, 1, 1, 0, 1];
```
### 默认绘图效果

```
bar(Y);
```
### 不烧心画法

```
labels = compose('Category-%d', 1:size(Y, 2));  % 等价于 labels = {'Category-1', 'Category-2', ...}
gnames = compose('Subject-%d', 1:size(Y, 1));   % 等价于 gnames = {'Subject-1', 'Subject-2', ...}
bHdl = bar(Y, 'LineWidth',1.5);
% 循环设置柱子颜色
for k = 1:length(bHdl)
    bHdl(k).FaceColor = CList(k, :);
end
% 设置坐标区域属性：字体、刻度、网格
'LineWidth',1.5, 'YGrid','on', 'GridLineStyle','--', 'GridAlpha',.1, ...
'XTick',1:size(Y, 1), 'XTickLabel',gnames)
% 设置坐标轴标签及标题
set(ax.Title, 'String','Bar Chart Title', 'FontSize',21)
% 设置图例
legend(labels, 'FontSize',15, 'Box','off')
```
## 带误差棒柱状图

### 原始数据

```
Y = [5, 6, 3, 2; 11, 6, 4, 6; 3, 9, 5, 6];
err = [.2, 1, .3, .1; .2, .4, .5, .2; .1, .2, .4, .3];
```
### 默认绘图效果

```
hold on
bHdl = bar(Y);
for k = 1:size(Y, 2)
    errorbar(bHdl(k).XEndPoints, Y(:,k), err(:,k), 'LineStyle','none', 'Color','k')
end
```
### 不烧心画法

```
CList = [110,182,254; 181,180,195; 255,191,0; 255,121,122]./255;
hold on
% 绘图的时候加粗线条
    errorbar(bHdl(k).XEndPoints, Y(:,k), err(:,k), 'LineStyle','none', ...
        'Color','k', 'LineWidth',1.5)
end
% 循环设置柱子颜色
end
% 设置坐标区域属性：字体、刻度
set(ax, 'FontSize',14, 'FontName','Times New Roman', 'TickLength',[.004,.002], ...
    'TickDir','out', 'LineWidth',1.5, 'XTick',1:size(Y, 1), 'XTickLabel',gnames)
% 设置坐标轴标签及标题
set(ax.Title, 'String','Bar Chart with Errorbar Title', 'FontSize',21)
% 设置图例
legend(bHdl, labels, 'FontSize',15, 'Box','off', 'Location','northwest')
```
## 带误差棒和散点的柱状图

### 原始数据

```
Y1 = rand([5, 4]).*2 + 2;
Y2 = rand([5, 4]).*2 + 1;
Y3 = rand([5, 4]).*3 + 3;
YY = {Y1, Y2, Y3};
mu = cell2mat(cellfun(@(x) mean(x), YY(:), 'UniformOutput',false));
sd = cell2mat(cellfun(@(x) std(x), YY(:), 'UniformOutput',false));
```
### 默认绘图效果

```
% 散点抖动幅度
jit = .06;
hold on
% 绘制柱状图
bHdl = bar(mu);
for k = 1:size(mu, 2)
    % 绘制抖动散点
    for n = 1:length(YY)
        J = (rand([size(YY{n}, 1) ,1]) - .5).*2.*jit;
        scatter(bHdl(k).XEndPoints(n) + J, YY{n}(:,k), 50, 'k')
    end
    % 绘制误差棒
    errorbar(bHdl(k).XEndPoints, mu(:,k), sd(:,k), 'LineStyle','none', 'Color','k')
end
ylim([0, 6])
```
### 不烧心画法

```
CList = [255,255,255; 115,115,115; 2,163,206; 120,123,175]./255;
labels = compose('Category-%d', 1:size(mu, 2));  % 等价于 labels = {'Category-1', 'Category-2', ...}
gnames = compose('Subject-%d', 1:size(mu, 1));   % 等价于 gnames = {'Subject-1', 'Subject-2', ...}
% 散点抖动幅度
jit = .06;
hold on
% 绘制柱状图
bHdl = bar(mu, 'LineWidth',1.5);
    % 绘制抖动散点
        scatter(bHdl(k).XEndPoints(n) + J, YY{n}(:,k), 60, ...
            [0,0,0], 'filled', 'LineWidth',1, ...
            'MarkerFaceColor','w', 'MarkerEdgeColor','k')
    end
    % 绘制误差棒
    errorbar(bHdl(k).XEndPoints, mu(:,k), sd(:,k), ...
        'LineStyle','none', 'Color','k', 'LineWidth',1.5)
end
ylim([0, 6])
% 循环设置柱子颜色
end
% 设置坐标区域属性：字体、刻度
    'TickDir','out', 'LineWidth',1.5, 'XTick',1:size(mu, 1), 'XTickLabel',gnames)
% 设置坐标轴标签及标题
set(ax.Title, 'String','Bar Chart with Errorbar and Scatter Title', 'FontSize',21)
% 设置图例
```
## 曲面图

### 原始数据

```
[X, Y] = meshgrid(linspace(0, 1, 150));
C = (1 - cos(X*2*pi)).*(1 - cos(Y*2*pi));
r  = (X - .5).^2 + (Y - .5).^2;
Z = abs(ifftn(exp(7i*rand(150))./r.^.9)).*C.^.2*30;
```
### 默认绘图效果

```
surf(X, Y, Z)
colorbar()
view([-30, 45])
```
### 不烧心画法

```
% 配色
CList = [0,0,0; 11,23,118; 23,61,121; 34,94,124;
    45,122,127; 54,135,112; 62,145,91; 74,155,70;
    111,164,80; 142,172,86; 170,179,92; 187,175,97;
    196,164,111; 215,178,152; 234,207,200; 253,251,251]./255;
% 将配色插值变得更细密
cmap = interp1(1:size(CList,1), CList, linspace(1, size(CList,1), 32));
colormap(cmap)
surf(X, Y, Z, 'EdgeColor','w', 'EdgeAlpha',.1)
colorbar('LineWidth',1, 'TickDirection','out')
view([-30, 45])
% 设置坐标区域属性：字体、刻度、边框、网格
set(ax, 'FontSize',14, 'FontName','Times New Roman', 'LineWidth',1, ...
    'Projection','perspective', 'GridLineStyle',':', 'GridAlpha',.1, ...
    'TickLength',[.02,.02])
% 设置坐标轴标签及标题
set(ax.ZLabel, 'String','Z-Label', 'FontSize',15)
set(ax.Title, 'String','Surf Plot Title', 'FontSize',21)
```
## 填充等高线图

### 原始数据

```
[X, Y] = meshgrid(-5:.1:5);
Z = Y.*sin(X) - X.*cos(Y);
```
### 默认绘图效果

```
contourf(X, Y, Z);
colorbar()
```
### 不烧心画法

```
contourf(X, Y, Z, 25, 'EdgeColor','w', 'EdgeAlpha',.5, 'LineWidth',1);
% 配色
CList = [8,64,129; 8,104,172; 43,140,190; 78,179,211; 123,204,196;
    168,221,181; 204,235,197; 224,243,219; 247,252,240]./255;
% 将配色插值变得更细密
colormap(cmap)
set(ax, 'FontSize',14, 'FontName','Times New Roman', 'NextPlot','add', ...
    'TickDir','out', 'LineWidth',1, 'TickLength',[.004,0], 'Box','off')
plot(ax.XLim, ax.YLim(2).*[1,1], 'Color',ax.XColor, 'LineWidth',1)
plot(ax.XLim(2).*[1,1], ax.YLim, 'Color',ax.YColor, 'LineWidth',1)
% 设置坐标轴标签及标题
set(ax.Title, 'String','Filled Contour Plot Title', 'FontSize',21)
```
## 热图

### 原始数据

```
X = rand(8, 12);
```
### 默认绘图效果

```
heatmap(X)
```
### 不烧心画法

```
rnames = compose('row-%d', 1:size(X, 1)); % 等价于 rnames = {'row-1', 'row-2', ...}
cnames = compose('col-%d', 1:size(X, 2)); % 等价于 cnames = {'col-1', 'col-2', ...}
imagesc(X)
% 将配色插值变得更细密
colormap(cmap)
set(ax, 'FontSize',14, 'FontName','Times New Roman', ...
    'DataAspectRatio',[1,1,1], ...
    'XTick',1:size(X, 2), 'YTick',1:size(X, 1), ...
    'XTickLabel',cnames, 'YTickLabel',rnames, ...
    'TickDir','out', 'LineWidth',1, 'TickLength',[0,0])
% 设置坐标轴标签及标题
set(ax.Title, 'String','Heatmap Title', 'FontSize',21)
for i = 1:size(X, 1)
    for j = 1:size(X, 2)
        tStr = num2str(X(i, j), '%.2f');
        % 按单元格背景灰度决定文字颜色：深底白字、浅底黑字
        tGray = rgb2gray(interp1(linspace(ax.CLim(1), ax.CLim(2), size(CList,1)), CList, X(i, j)));
        text(j, i, tStr, 'FontSize',9, 'FontName','Times New Roman', ...
            'HorizontalAlignment','center', 'VerticalAlignment','middle', ...
            'Color', (tGray(1) < .5).*[1, 1, 1]);
    end
end
```
## 相关性热图

### 原始数据

```
% 随便捏造了点数据
rng(666)
X = randn(20,12) + [(linspace(-1,2.5,20)').*ones(1, 5), ...
                    (linspace(.5,-.7,20)').*ones(1, 3), ...
                    (linspace(.9,-.2,20)').*ones(1, 4)].*1.5;
% 求相关系数矩阵
[rho, pval] = corr(X);
```
### 默认绘图效果

```
heatmap(rho)
```
### 不烧心画法

```
CList = [158,1,66; 221,74,76; 249,142,82; 254,211,129; 255,255,190;
    215,239,155; 137,208,165; 63,150,183; 94,7,162]./255;
rnames = compose('row-%d', 1:size(rho, 1)); % 等价于 rnames = {'row-1', 'row-2', ...}
cnames = compose('col-%d', 1:size(rho, 2)); % 等价于 cnames = {'col-1', 'col-2', ...}
% 显著性阈值 p < 0.05 -> '*', p < 0.01 -> '**', p < 0.001 -> '***'
levels = [0.05, 0.01, 0.001];
% mode = 1 仅数值 | mode = 2 仅显著性标志 | mode = 3 数值及显著性标志
mode = 3;
imagesc(rho)
clim([-1, 1])
% 将配色插值变得更细密
colormap(cmap)
    'XTick',1:size(rho, 2), 'YTick',1:size(rho, 1), ...
% 设置坐标轴标签及标题
set(ax.Title, 'String','Correlation Heatmap Title', 'FontSize',21)
for i = 1:size(rho, 1)
    for j = 1:size(rho, 2)
        % 绘制文本信息及显著性标记
        switch mode
            case1, tCell = num2str(rho(i, j), '%.2f');
            case2, tCell = repmat('*', 1, sum(pval(i, j) < levels));
            case3, tCell = {repmat('*', 1, sum(pval(i, j) < levels)); num2str(rho(i, j), '%.2f')};
        end
        tGray = rgb2gray(interp1(linspace(ax.CLim(1), ax.CLim(2), size(CList,1)), CList, rho(i, j)));
        text(j, i, tCell, 'FontSize',9, 'FontName','Times New Roman', ...
    end
end
```
## 无向网络图

### 原始数据

```
h = WattsStrogatz(500, 25, 0.2);
% Copyright 2015 The MathWorks, Inc.
function h = WattsStrogatz(N, K, beta)
% H = WattsStrogatz(N, K, beta) returns a Watts-Strogatz model graph with N
% nodes, N*K edges, mean node degree 2*K, and rewiring probability beta.
%
% beta = 0 is a ring lattice, and beta = 1 is a random graph.
% Connect each node to its K next and previous neighbors. This constructs
% indices for a ring lattice.
s = repelem((1:N)', 1, K);
t = s + repmat(1:K, N, 1);
t = mod(t-1, N) + 1;
% Rewire the target node of each edge with probability beta
for source = 1:N
    switchEdge = rand(K, 1) < beta;
    newTargets = rand(N, 1);
    newTargets(source) = 0;
    newTargets(s(t == source)) = 0;
    newTargets(t(source, ~switchEdge)) = 0;
    [~, ind] = sort(newTargets, 'descend');
    t(source, switchEdge) = ind(1:nnz(switchEdge));
end
h = graph(s,t);
end
```
### 默认绘图效果

```
plot(h, 'NodeColor','k', 'EdgeAlpha',0.1)
```
### 不烧心画法

```
H = plot(h, 'NodeColor','k', 'EdgeAlpha',0.1, 'EdgeColor','k');
% 计算节点度数，并据此映射节点大小与颜色
deg = degree(h);
H.MarkerSize = 2*sqrt(deg - min(deg) + 1);
H.NodeCData = deg;
colormap(winter)
set(ax, 'FontSize',14, 'FontName','Times New Roman', 'LineWidth',1)
set(ax.Title, 'String','Watts-Strogatz Graph', ...
    'Interpreter','latex', 'FontSize',21)
axis tight equal
set(ax.XLabel, 'String', '$N = 500$ nodes, $K = 25$, and $\beta = 0.15$', ...
    'Interpreter','latex', 'FontSize',15)
```
# 完

### gitee 仓库

- https://gitee.com/slandarer/matlab-bsx

## 相关资源

| 重要度 | 类型 | 资源 | 说明 |
| --- | --- | --- | --- |
| ★★★ | 代码仓库 | **[slandarer/matlab-bsx](https://gitee.com/slandarer/matlab-bsx)** | 文章全部美化绘图示例代码的 Gitee 仓库，可直接复用配色与属性设置模板。 |

### 文中提及（无链接）

- **fitlm / predict（MATLAB 统计工具箱）**（工具/软件包）：用于曲线拟合与 95% 置信带计算，是拟合图示例的核心函数。
- **WattsStrogatz 网络生成函数**（工具/软件包）：文中用于生成 Watts-Strogatz 小世界网络数据，作为网络图示例的输入。
