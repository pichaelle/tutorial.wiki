```Python

class ProbPlotData(pd.Series):
    def __init__(self, data=None, index=None, dtype='float64', 
                 name=None, copy=False, fastpath=False, *args, **kwargs):
        s = pd.Series(data, index, dtype, name, copy, fastpath)
        s = s.sort_values()
        ppf = stats.norm.ppf([(x+0.5)/len(s) for x in range(len(s))])
        super().__init__(s.values, index=ppf)
        self.sigmaLevel = 6

    @property
    def sigmaLevel(self):
        return self._sigmaLevel

    @sigmaLevel.setter
    def sigmaLevel(self, n):
        self._sigmaLevel = n

    def set_spec(self, a, b, color='red', linewidth=1):
        spec_max = spec_min = np.nan
        self.specLineColor = color
        self.specLineWidth = linewidth

        if isinstance(b, str):
            return
        elif isinstance(a, str):
            if a in '≦<＜':
                spec_max = b
            elif a  in '≧>＞':
                spec_min = b
            elif a in '＝=':
                spec_min = b
                spec_max = b
        else:
            spec_min = a
            spec_max = b

        self.spec_min = pd.Series(
            [-self.sigmaLevel-1, self.sigmaLevel+1],
            [spec_min, spec_min])

        self.spec_max = pd.Series(
            [-self.sigmaLevel-1, self.sigmaLevel+1],
            [spec_max, spec_max])

    def probplot(self, ax, style='.', color='blue', linewidth=0.5, 
                 fontsize=14, *args, **kwargs):

        yrange = self.sigmaLevel * np.array([-1, 1])
        xrange = self.mean() + self.std() * yrange
        self.fittedLine = pd.Series(yrange, xrange)

        s = pd.Series(self.index, self.values)
        s.plot(style=style, color=color, ax=ax, *args, **kwargs)
        self.fittedLine.plot(color=color, ax=ax, linewidth=0.5)

        ymin, ymax = ax.get_ylim()
        _ymin, _ymax = min(int(round(ymin)), -self.sigmaLevel), max(int(round(ymax)), self.sigmaLevel)

        self.spec_min.plot(color=self.specLineColor, linewidth=self.specLineWidth, ax=ax)
        self.spec_max.plot(color=self.specLineColor, linewidth=self.specLineWidth, ax=ax)

        xmin, xmax = ax.get_xlim()

        ax.tick_params(labelbottom=False)
        ax.tick_params(labelleft=False)
        ax.tick_params(which='both', width=0)

        _dy = stats.norm.cdf(range(-_ymin, _ymax+1))
        dy=stats.norm.ppf(_dy, loc=0, scale=1)

        ax.hlines(dy, xmin, xmax, color='grey', linewidth=0.5)
        plt.vlines(ax.get_xticks(), ymin, ymax, color='grey', linewidth=0.5)

        ax.set_xlim([xmin,xmax])
        ax.set_ylim([ymin,ymax])

        for i in ax.get_xticks()[1:-1]:
            plt.text(float(i), ymin-0.1, f'{round(i, 10)}', 
                     ha = 'center', va = 'top', fontsize=fontsize)

        for i, v in enumerate(dy):
            plt.text(xmin-0.01, dy[i], f'{round(v, 10):.0f}σ = {_dy[i]:.6%}', 
                     ha = 'right', va = 'center', fontsize=fontsize)

        return ax


probPlotData = ProbPlotData(raw_data)

probPlotData.head()

probPlotData.set_spec(39.5, np.nan)

fig = plt.figure(figsize=(12, 9))
ax = fig.add_subplot(1,1,1)

probPlotData.sigmaLevel = 2
probPlotData.probplot(ax)

```